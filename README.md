# Mini-app AI: Tro ly on thi

Ung dung web danh cho sinh vien nam nhat. Nguoi dung dan bai hoc vao app, AI tao tom tat, 10 cau trac nghiem va so do tu duy.

## Chay tren may tinh ca nhan

- Cai Node.js 18 tro len.
- Tao file `.env` bang cach copy `.env.example`.
- Dien API key vao `GEMINI_API_KEY` trong `.env`.
- Mo Terminal tai thu muc du an va chay `npm start`.
- Mo `http://localhost:3000`.

## Dua app len Internet de ca lop truy cap (Render)

**Quan trong:** Khong tai file `.env` len GitHub va khong gui API key cho nguoi khac. File `.gitignore` da bo qua `.env` neu dung Git.

### 1. Dua ma nguon len GitHub

1. Dang nhap GitHub va tao repository moi. Co the de Private.
2. Tai len cac muc/file: `server.js`, `package.json`, `.gitignore`, `README.md`, va thu muc `public`.
3. Khong tai len file `.env`. File `.env.example` khong chua key that va co the bo qua.

### 2. Tao dich vu tren Render

1. Dang nhap Render bang tai khoan GitHub: https://render.com
2. Chon **New** -> **Web Service**.
3. Ket noi repository vua tao.
4. Chon Runtime **Node**.
5. Nhap **Build Command**: `npm install`
6. Nhap **Start Command**: `npm start`
7. Chon Free de thu nghiem (neu tuy chon Free hien thi).

### 3. Them API key tren Render

Trong phan **Environment** cua Web Service, them cac bien:

- `GEMINI_API_KEY` = API key Gemini moi cua ban
- `GEMINI_MODEL` = `gemini-3.8-flash`

Khong can them `PORT`; Render tu cap PORT cho dich vu. Server da lang nghe tren `0.0.0.0` va dung `process.env.PORT`.

Bam **Deploy Web Service**. Khi deploy thanh cong, Render cap mot dia chi dang `https://ten-app.onrender.com`. Gui dia chi nay cho lop; cac may can co Internet.

### Luu y ve goi Free

Dich vu Free cua Render co the tu tam dung sau 15 phut khong co truy cap; lan mo tiep theo co the mat khoang mot phut de khoi dong lai. Hay mo thu link truoc gio thuyet trinh. Xem gioi han moi nhat tai https://render.com/docs/free.

## Cach su dung

1. Bam `Dùng bài mẫu` hoac dan noi dung bai hoc.
2. Bam `Tạo bộ ôn thi`.
3. Xem tom tat, y chinh, so do tu duy va lam 10 cau trac nghiem.

AI co the co sai sot; hay doi chieu voi bai giang va tai lieu cua giang vien.
