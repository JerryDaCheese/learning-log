## Một số lệnh git
- git config --global user.[...]
- git init: khởi tạo git
- git status: xem trạng thái thư mục làm việc và vùng chờ: tệp nào thay đổi, đã chọn để commit hay chưa, tệp nào chưa được theo dõi.
- git add: thêm các thay đổi vào vùng staging
- git commit : tạo commit — mốc lưu từ nội dung trong vùng chờ. Thông điệp commit chỉ là phần mô tả đi kèm.
- git merge:
    ```python
    git switch A
    git merge B 
    ```
    -> Đứng tại A, tích hợp B vào A; B không thay đổi

- git push: Đẩy commit từ local lên remote
- git fetch: Tải dữ liệu mới từ remote về, chưa tích hợp vào nhánh đang làm việc
-  git pull: Tải dữ liệu mới về rồi tích hợp vào nhánh hiện tại bằng merge hoặc rebase tùy cấu hình
    

- git diff:
    - git diff: Working dir vs Staging area
    - git diff --staged hoặc git diff --cached: Staging area vs HEAD
    - git diff HEAD: Working dir vs HEAD
    - git diff HEAD~3 HEAD: commit của 3 lần trước và commit hiện tại
    - git diff main develop: so sánh trạng thái code tại commit đầu nhánh main với commit đầu nhánh develop, theo chiều từ main sang develop.

- git restore: hoàn tác (undo) các thay đổi cục bộ 
    - git restore <file_name>: undo các file chưa add
    - git restore --staged <file_name> : undo các file đã add
    - git restore --source <commit_id> <file_name> : undo đến 1 commit trong quá khứ

- git reset:
    - git reset --soft HEAD~1: lùi HEAD về 1 commit trước đó, nhưng giữ nguyên staging và code, có thể commit lại ngay
    - git reset --mixed HEAD~1 hoặc git reset HEAD~1 (mặc định): mất staging, muốn commit lại phải git add nhưng code mới còn nguyên
    - git reset --hard HEAD~1: xóa toàn bộ code mới, mất staging 

** HEAD trỏ tới commit hiện tại đang đứng

