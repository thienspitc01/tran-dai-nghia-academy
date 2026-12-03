# Trần Đại Nghĩa Academy

Web app học tập và luyện tập cho học sinh lớp 4–5 định hướng khảo sát vào lớp 6 Trường THCS và THPT Trần Đại Nghĩa.

## MVP
- Dashboard, 4 môn học, 5 cấp độ học tập.
- Luyện tập trắc nghiệm, chấm điểm và giải thích đáp án.
- Bài mô phỏng và lịch sử kết quả trên thiết bị; nếu đăng nhập, kết quả được gửi lên Supabase.
- Đăng ký username/email/password, đăng nhập email/password, khôi phục mật khẩu.
- Trang quản trị mẫu và cài đặt link ủng hộ.

## Local development
```bash
npm install
cp .env.example .env.local
npm run dev
```
Set `VITE_SUPABASE_URL` and `VITE_SUPABASE_ANON_KEY` in `.env.local`. Never expose a service-role key in frontend code.

## Supabase
Run `supabase/schema.sql` in Supabase SQL Editor. Register `thienspitc@gmail.com`, then grant the admin role using the SQL instruction at the end of the schema file. Configure Auth redirect URLs and SMTP for reliable password reset email.

## Vercel
Import this repository. Framework: Vite; build command: `npm run build`; output directory: `dist`. Add `VITE_SUPABASE_URL` and `VITE_SUPABASE_ANON_KEY`.

## Content note
The included questions are original sample questions for UI testing, not official past exam questions and not a complete representation of any year's admissions assessment. Expand and academically review the question bank before public launch.

## MVP limitations
Quiz history is stored locally and optionally submitted to Supabase. Full question/topic CRUD and globally shared support-link configuration still need development; the current support link is local-browser storage. The app currently signs in by email; username is collected at signup.
