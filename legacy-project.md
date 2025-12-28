# Legacy Project

- Tất cả các thành phần ngoài đã có sẵn rồi: router, middleware (validation, auth), connection to redis, database, orm. Có thể học tập cách các coder cũ xử lý như thế nào để follow theo
- Thành phần business logic sẽ là thành phần khác biệt trong ticket mình đang làm và ticket trước 
- Tưởng tượng như cái business logic là cái nhân, thì tất cả các thành phần vỏ bên ngoài đã có sẵn rồi, mình học tập follow theo những cách làm cũ là xong.
- Tiếp theo khi xử lý business logic, thì thực chất nó cũng được chia ra làm nhiều thành phần nhỏ: get cái gì, tạo cái gì, lưu cái gì, gửi event đi đâu, gửi mail,... - những thành phần này cũng là thành phần chung có thể follow theo pattern trước.
- Trước khi implement ticket thì break down nó ra thành nhiều thành phần:
  - router
  - middleware
  - business logic
  - third party api call
  - model and database
  
  Ở mỗi thành phần này có thể hỏi AI cả project xem pattern chung là gì rồi implement theo
  
- Đối với các logic về iac (infrastructure as code) thì thực chất nó cũng chia ra thành nhiều thành phần nhỏ:
  - Computing service (lambda, virtual machine, container app) 
  - Storage service (database, blob storage, redis, queue)
  - Load balancer (API gateway,..)
  - Permission (tạo quyền, gán resource quyền làm gì ...)
  
  Hoàn toàn có thể follow theo pattern dự án hiện tại để thêm resource mới vào iac
