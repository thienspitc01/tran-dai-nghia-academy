# Trần Đại Nghĩa Academy

Web app học tập và luyện tập cho học sinh lớp 4–5 định hướng khảo sát vào lớp 6 Trường THCS và THPT Trần Đại Nghĩa.

## Chức năng MVP
- Dashboard, 4 môn học, 5 cấp độ học tập.
- Luyện tập trắc nghiệm, chấm điểm và giải thích đáp án.
- Thi thử mô phỏng và lịch sử kết quả trên thiết bị.
- Đăng ký bằng username/email/password, đăng nhập email/password và khôi phục mật khẩu qua Supabase Auth.
- Khu vực quản trị mẫu và cấu hình link ủng hộ.
- Responsive desktop/mobile.

## Local development
```bash
npm install
cp .env.example .env.local
npm run dev
```
Set `VITE_SUPABASE_URL` and `VITE_SUPABASE_ANON_KEY` in `.env.local`.

## Supabase
Run `supabase/schema.sql` in the Supabase SQL Editor. Register `thienspitc@gmail.com`, then follow the admin role instructions at the end of the SQL file. Configure Auth redirect URLs and SMTP for password reset.

Never expose the Supabase service-role key in frontend environment variables.

## Vercel
Import this repository. Framework: Vite; build command: `npm run build`; output directory: `dist`. Add `VITE_SUPABASE_URL` and `VITE_SUPABASE_ANON_KEY`.

## Content note
Current questions are original sample questions for UI testing, not official past exam questions or a complete representation of any year's admissions assessment. Review and expand the question bank before public launch.

## MVP limitations
Quiz history and support URL are currently stored in localStorage. Full cloud sync, complete content CRUD, and globally shared support-link settings remain future work.