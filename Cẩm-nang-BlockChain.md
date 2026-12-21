# Cẩm nang A5 — Blockchain (Bản Hình Ảnh Trực Quan)

> Nhìn hình **5 giây hiểu ngay** · Chép gọn giấy **A5** · Mọi ý đều dẫn **file, dòng code & API thật**.

---

## 1. Bức tranh 10 giây: Hệ thống đang chạy gì?

![Bức tranh tổng thể Blockchain trong dự án](cam_nang_blockchain_img/01_buc_tranh_tong_the.png)

- **Không phải** tiền ảo hay Ethereum (0 file `.sol`; `on_chain=False` ở 3 endpoint).
- **Chính là** sổ kiểm toán nội bộ: **PostgreSQL + SHA-256 + Hash-chain + Cây Merkle**.

---

## 2. Lớp 1 — Chuỗi mắt xích sự kiện (`marketplace_provenance`)

![Chuỗi mắt xích sự kiện Provenance](cam_nang_blockchain_img/02_chuoi_provenance.png)

- Sửa 1 chữ ở Khối #2 → mã `record_hash` đổi → **đứt liên kết** với Khối #3.
- Máy quét `_inspect_registry_break` bắt 3 lỗi: `payload_hash_mismatch`, `unexpected_genesis_previous`, `previous_hash_mismatch`.

---

## 3. Lớp 2 — Giải mã Cây Merkle v2 & Merkle Proof

![Cơ chế dựng cây Merkle v2 từ 3 review lẻ](cam_nang_blockchain_img/03_cay_merkle_v2.png)

![Cơ chế Merkle Proof xác minh 1 bài và hiệu ứng lan truyền](cam_nang_blockchain_img/03b_merkle_proof_va_phat_hien.png)

- Dựng cây từ dưới lên theo **32 byte thô** (`bytes.fromhex`), tầng lẻ tự nhân đôi lá cuối kiểu Bitcoin (`L3 + L3`).
- Xác minh 1 bài trong lô 1.000 bài chỉ cần **10 mã proof (~320 byte)** kèm vị trí `left`/`right`; sửa 1 ô điểm làm lệch từ lá lên tới đỉnh `merkle_root`.

---

## 4. Đường đi 1 review & Lớp 3 — Khóa file CSV

![Luồng 1 review và khóa toàn vẹn CSV](cam_nang_blockchain_img/04_luong_chay_va_csv.png)

- Bản gốc giữ bất biến, luồng nền quét SHA-256 bản copy mỗi **300 giây**.
- Lệch thì chọn **Khôi phục gốc** (`_restore_dataset_copy`) hoặc **Chốt bản mới** (`_promote_dataset_version`).

---

## 5. Ví dụ thật trên sàn: Chạm trộm Review #405 (3 kiểu)

![Ví dụ thực tế trên sàn khi review bị chạm trộm theo 3 kiểu](cam_nang_blockchain_img/06_vi_du_thuc_te_tren_san.png)

- Sửa chữ → `normalized_hash`, lá v2 và `merkle_root` đều lệch (`merkle_valid=False`).
- Sửa lén điểm AI (giữ nguyên chữ) → **lá v2 vẫn bắt được** vì khóa kèm nhãn/xác suất/model.

---

## 6. Công đoạn nào dùng cơ chế bảo vệ nào?

![Phân loại cơ chế bảo vệ và công đoạn áp dụng trên sàn](cam_nang_blockchain_img/07_ban_do_cong_nghe_theo_cong_doan.png)

- Dự án **không dùng AES/RSA** (mã hóa hai chiều); mật khẩu dùng **PBKDF2-HMAC-SHA256 (120.000 vòng)**.
- Các lớp còn lại dùng **họ băm SHA-256** để khóa định danh, nối xích sự kiện, niêm phong lô và đối chiếu file.

---

## 7. Kịch bản Demo & 2 câu phản biện khó

![Kịch bản demo phá hoại, phát hiện và khôi phục](cam_nang_blockchain_img/05_demo_pha_hoai_khoi_phuc.png)

- Demo ghi bản gốc vào **RAM** (`TAMPER_BACKUP`) — lỗi ngoài demo thiếu RAM trả mã **`409`**.
- `reseal_chain` chỉ **tính lại chuỗi hash**, không tự khôi phục nội dung cũ đã mất.

---

## 8. Bảng tra "Nói có sách, mách có chứng"

| Hạng mục | File & dòng code | Bảng DB / API thật |
|---|---|---|
| Băm mật khẩu (120k vòng + salt) | `MaNguon/BlockChain/marketplace.py:131-141` | `PBKDF2-HMAC-SHA256` · `hmac.compare_digest` |
| Cờ cục bộ `on_chain=False` | `MaNguon/BlockChain/blockchain_api.py:1080, 1310, 1981` | `_events`, `_results`, `/verify/...` |
| Chuỗi Provenance + khóa luồng | `MaNguon/BlockChain/marketplace.py:46, 343-380` | `marketplace_provenance` (`schema:114`) |
| Quét đứt xích + cache `20s` | `MaNguon/BlockChain/blockchain_api.py:1085, 1095-1201` | `_inspect_registry_break` |
| Lá v2 & đỉnh Merkle | `MaNguon/BlockChain/marketplace_ml.py:13-65` | `marketplace_prediction_batches` (`:128`) |
| Merkle Proof & xác minh 4 cửa | `MaNguon/BlockChain/blockchain_api.py:1014, 1875` | `GET /api/blockchain/verify/<batch>/<review>` |
| Quét nền AI (`500/cụm, 1000/lô`) | `MaNguon/BlockChain/marketplace.py:53-54, 934-1217` | `_background_scan_worker` |
| Duyệt tag & tính lại Merkle | `MaNguon/BlockChain/marketplace.py:456, 1988-2143` | `_admin_approve_ml_decisions` |
| Khóa/diff/khôi phục/chốt CSV | `MaNguon/BlockChain/blockchain_api.py:200, 335, 494, 546, 734` | `blockchain_dataset_integrity` (`:259`) |
| Luồng nền quét CSV mỗi `300s` | `MaNguon/BlockChain/api_server.py:799` · `config.py:305` | `~/.trustreview/dataset_integrity` (`:32`) |
| Tra chéo hash 5 nguồn | `MaNguon/BlockChain/blockchain_api.py:1810` | `GET /api/blockchain/verify/hash` |
| Ví `0x...` mô phỏng (user/shop) | `marketplace.py:144` · `marketplace_catalog.py:114` | `marketplace_users` · `marketplace_products` |
| SHA-256 phía trình duyệt | `BlockChain_Luu_Ket_Qua_Phan_Loai_Review/js/common/Bam.js:8,16,23` | Web Crypto (`localhost`/HTTPS) |
| Demo phá hoại & khôi phục | `MaNguon/BlockChain/blockchain_api.py:22, 1993, 2020, 2093, 2111` | `POST /demo/tamper`, `/provenance/repair` |
| Tiền tố toàn bộ API Blockchain | `MaNguon/BlockChain/blockchain_api.py:2266-2268` | `/api/blockchain/*` |
