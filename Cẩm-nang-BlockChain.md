# Cẩm nang A5 — Blockchain trong Dự án

> Mọi khẳng định đều trỏ tới file, dòng code, hàm, bảng DB hoặc API đang tồn tại trong repo.

---

## 1. Bản chất thật (nói thẳng vấn đề)

- **Không có tiền ảo, không đào coin (PoW), không Ethereum/Solidity/Smart Contract:** Quét toàn repo không có file `.sol`, `hardhat`, `foundry`, `truffle`, `ganache`.
- **Thực chất:** Hệ thống **mã hóa thông tin các hoạt động xảy ra trên sàn giả lập** và **đảm bảo toàn vẹn nội dung** dùng **PostgreSQL + SHA-256 + Hash-chain + Cây Merkle**.

- **Bài toán giải quyết:** Ngăn sửa lén nội dung review, đổi lén nhãn/xác suất AI chấm, hoặc sửa file CSV gốc mà không để lại dấu vết.

> **Ẩn dụ dễ hiểu (SHA-256):** Giống máy tạo "dấu vân tay số" 64 ký tự. Sửa 1 dấu phẩy thì vân tay đổi hoàn toàn và không dịch ngược lại chữ gốc được.

---

## 2. Ba lớp bảo vệ chính + Công cụ phụ trợ

```text
[1] Sự kiện lịch sử review  ──► Chuỗi mắt xích Provenance (Hash-chain)
[2] Kết quả AI chấm theo lô ──► Cây Merkle v2 + Merkle Proof từng review
[3] File dữ liệu CSV đầu vào──► Khóa SHA-256, quét nền 5 phút, diff & promote
[+] Phụ trợ                 ──► Tra hash 5 nguồn, ví mô phỏng, băm trình duyệt
```

### Lớp 1: Chuỗi mắt xích sự kiện (`marketplace_provenance`)
- **Bảng DB:** `ThuMucChienKhai/db/marketplace_schema.sql:102` (`marketplace_review_events`) và `:114` (`marketplace_provenance`).
- **Cách ghi:** `MaNguon/BlockChain/marketplace.py:343-380` (`_event_and_provenance`):
  1. Ghi sự kiện nghiệp vụ lấy `event_id` + `occurred_at`.
  2. Giữ khóa `PROVENANCE_LOCK` (`marketplace.py:46`) đọc `record_hash` cuối cùng tránh 2 luồng đứt xích.
  3. Đóng JSON 6 trường (`sort_keys=True`): `review_id`, `event_id`, `content_hash`, `previous_record_hash`, `event_type`, `occurred_at`.
  4. Băm SHA-256 ra `record_hash` rồi chèn vào bảng.
- **Cách phát hiện sửa trộm:** `MaNguon/BlockChain/blockchain_api.py:1095-1201` (`_inspect_registry_break`, cache TTL `20.0` giây tại `:1085`) kiểm 3 luật trên từng mắt xích:
  - `payload_hash_mismatch`: băm lại `payload_text` khác `record_hash`.
  - `unexpected_genesis_previous`: dòng gốc `csv_import` nhưng lại có `previous_record_hash`.
  - `previous_hash_mismatch`: dòng sau không trỏ đúng `record_hash` của dòng liền trước.

### Lớp 2: Cây Merkle v2 & Bằng chứng từng review (`merkle_root`)
- **Bảng DB:** `marketplace_schema.sql:128` (`marketplace_prediction_batches`) và `:143` (`marketplace_predictions`).
- **Công thức lá v2** (`LEAF_VERSION = 2`, `MaNguon/BlockChain/marketplace_ml.py:13`):
  - `leaf_payload` (`:16-33`): nối bằng `|` đúng 6 trường `v2|normalized_hash|ml_category|predicted_label|fake_probability(6 số lẻ)|model_version`.
  - `leaf_hash` (`:36-45`): SHA-256 UTF-8 của chuỗi trên ra 64 ký tự hex.
- **Gộp đỉnh cây:** `merkle_root` (`marketplace_ml.py:48-65`) và `_merkle_root` (`blockchain_api.py:1001-1011`) ghép cặp băm lên tầng trên (tầng lẻ nhân đôi phần tử cuối).
- **Chứng minh 1 review thuộc lô (không cần tải cả lô):**
  - `_merkle_proof` (`blockchain_api.py:1014-1049`): trả `(root, proof, leaf_hash)` kèm từng cặp trái/phải.
  - API `GET /api/blockchain/verify/<batch>/<review>` (`blockchain_api.py:1875`): kiểm đủ 4 điều kiện (tồn tại review, tồn tại lô, `merkle_valid`, `hash_chain_valid`).
- **Nơi tự tính lại Merkle root khi dữ liệu/nhãn đổi:**
  - Quét nền AI: `_background_scan_worker` (`marketplace.py:934-1217`; cụm `SCAN_CHUNK_SIZE=500` tại `:53`, cỡ lô `BATCH_MAX_REVIEWS=1000` tại `:54`).
  - Admin duyệt/từ chối tag ML: `_admin_approve_ml_decisions` (`marketplace.py:1988-2143`) gọi `_refresh_review_batch_merkle_roots` (`marketplace.py:456-477`).

### Lớp 3: Khóa toàn vẹn file CSV (`blockchain_dataset_integrity`)
- **Bảng DB:** `marketplace_schema.sql:247` (`blockchain_datasets`) và `:259` (`blockchain_dataset_integrity`).
- **Nơi lưu file gốc/copy:** `DATASET_INTEGRITY_DIR = Path.home() / ".trustreview" / "dataset_integrity"` (`MaNguon/config.py:32`).
- **Các thao tác chính** (`MaNguon/BlockChain/blockchain_api.py`):
  - Đăng ký & khóa SHA-256: `_register_dataset_csv` (`:200-251`) / `POST /api/blockchain/dataset/register` (`:1783`).
  - Thay bản copy mô phỏng lệch (+ cảnh báo `???` do Excel lưu sai mã): `_replace_dataset_copy` (`:254-293`).
  - Quét đối chiếu 7 trạng thái (`intact`, `missing_*`, `*_modified`): `_scan_dataset_integrity` (`:335-419`) / `POST /api/blockchain/dataset/scan` (`:1790`).
  - Quét nền tự động: `dataset_integrity_loop` (`MaNguon/BlockChain/api_server.py:799-820`), chu kỳ `300` giây (`MaNguon/config.py:305`).
  - So lệch từng ô & bỏ qua lệch định dạng số (`1` vs `1.0`): `_dataset_diff` (`:734-935`).
  - Khôi phục copy từ gốc khớp hash: `_restore_dataset_copy` (`:494-543`).
  - Chốt phiên bản mới giữ nguyên gốc cũ (`parent_dataset_id`, `parent_root`): `_promote_dataset_version` (`:546-731`).

### Phụ trợ đáng nhớ khi thuyết trình
- **Tra chéo 1 mã hash qua 5 nguồn:** `GET /api/blockchain/verify/hash` (`blockchain_api.py:1810`) tìm đồng thời ở `collection_entry`, `dataset`, `review`, `batch_merkle_root`, `provenance`.
- **Ví `0x...` và hash định danh mô phỏng (tất định, không dùng private key):**
  - Tài khoản: `_user_blockchain_identity` (`marketplace.py:144-155`), lưu `marketplace_users` (`marketplace_schema.sql:2`).
  - Gian hàng: `get_shop_for_category` (`marketplace_catalog.py:114-130`), lưu `marketplace_products` (`marketplace_schema.sql:17`).
- **Tự băm kiểm chứng trên trình duyệt:** `BlockChain_Luu_Ket_Qua_Phan_Loai_Review/js/common/Bam.js` — `chuanHoaNoiDung` (`:8`), `bamSha256` (`:16`), `bamNoiDung` (`:23`) dùng Web Crypto (`localhost`/HTTPS).
- **Truy vết đa chiều phía Admin:** `_admin_provenance_query` (`marketplace.py:2146-2450`) nối Review → Shop/Sản phẩm → Tài khoản/Ví → Lô Merkle → Provenance.
- **Tất cả API Blockchain đều dưới tiền tố `/api/blockchain`:** `handle_request` (`blockchain_api.py:2266-2309`, `prefix` tại `:2268`).

---

## 3. Luồng chạy 1 review từ đầu tới cuối

```text
1. Khách viết / Nạp CSV ──► _review_hash (marketplace.py:158) băm nội dung chuẩn hóa
2. Ghi sự kiện + nối sổ ──► _event_and_provenance (marketplace.py:343) → marketplace_provenance
3. AI quét theo lô      ──► _background_scan_worker (marketplace.py:934) → tạo lô & leaf_hash v2
4. Niêm phong lô        ──► _refresh_batch_merkle_root (marketplace.py:419) → merkle_root
5. Admin duyệt/từ chối  ──► _admin_approve_ml_decisions (marketplace.py:1988) → tính lại root + ghi sự kiện
6. Đối chiếu toàn vẹn   ──► GET /api/blockchain/verify/<batch>/<review> (blockchain_api.py:1875)
```

---

## 4. Kịch bản Demo phá hoại & khôi phục (giải thích đúng sự thật)

| Bước | Endpoint / Hàm | Điều gì thật sự xảy ra |
|---|---|---|
| Phá hoại | `POST /api/blockchain/demo/tamper` (`blockchain_api.py:2020`) | Cất bản gốc vào RAM `TAMPER_BACKUP["active"]` (`:22`, `:2054`), rồi gắn ` [TAMPERED_DEMO]` vào `payload_text` trong DB. |
| Phát hiện | `GET /api/blockchain/demo/tamper/status` (`:1993`) → `_inspect_registry_break` (`:1095`) | Dừng ngay tại mắt xích đầu tiên bị lệch, trả `record_id`, `batch_key`, `break_kind`, `payload_preview`. |
| Khôi phục | `POST /api/blockchain/provenance/repair` (`:2093`, `mode=restore`) / `POST /demo/restore` (`:2090`) → `_repair_provenance_break` (`:2111`) | Trả lại `payload_text` từ `TAMPER_BACKUP` hoặc gỡ `[TAMPERED_DEMO]`. Lỗi ngoài demo (không có bản RAM) trả mã `409`. |
| Niêm phong lại | `POST /api/blockchain/provenance/repair` (`:2093`, `mode=reseal_chain`) | Tính lại `record_hash` + `previous_record_hash` từ điểm gãy tới cuối chuỗi; **không** tự khôi phục nội dung đã mất. |

---

## 5. Hai câu hỏi khó & cách trả lời trung thực

1. *"Sao không dùng Ethereum/Solidity?"*  
   → Sàn cần lọc/tìm kiếm hàng chục nghìn review tức thì; lưu toàn bộ chữ lên public chain vừa chậm vừa tốn phí. Đồ án giữ dữ liệu trên PostgreSQL và khóa dấu vết bằng SHA-256 hash-chain + Merkle tree (`on_chain=False`).
2. *"Admin có quyền sửa thẳng DB rồi chạy `reseal_chain` thì sao?"*  
   → Đúng là bản đồ án nội bộ chỉ chống sửa lén ngoài quy trình, chưa chặn tuyệt đối quyền admin DB. Hướng mở rộng thực tế: định kỳ neo `merkle_root` + `record_hash` cuối lên nơi lưu bất biến độc lập bên ngoài.

---

## 6. Sổ tay tra nhanh bảng DB (`ThuMucChienKhai/db/marketplace_schema.sql`)

- `marketplace_users` (`:2`), `marketplace_products` (`:17`), `marketplace_reviews` (`:59`)
- `marketplace_review_events` (`:102`), `marketplace_provenance` (`:114`)
- `marketplace_prediction_batches` (`:128`), `marketplace_predictions` (`:143`)
- `blockchain_collections` (`:226`), `blockchain_collection_entries` (`:235`)
- `blockchain_datasets` (`:247`), `blockchain_dataset_integrity` (`:259`)

