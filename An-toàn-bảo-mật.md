# Bị chèn backlink quảng cáo google
## Tắt quản cáo trên google search
* B1. Lấy quyền quản trị tên miền bằng cách add file google.html từ trang https://search.google.com/
* B2. Vào google search: site:trang web để xem các trang đang được google đánh index.
* B3. Vào chức năng xóa url: xóa các url không liên quan.
## Rà soát nguyên nhân:
* B1. Cop log những ngày tình nghi ra 1 chỗ khác
* B2. Theo dấu từ logs.
## Kiểm tra code: 
* B1. Các file đã bị thay đổi từ ngày khả nghi đến ngày trong windown (hay bị sửa trong file vendor)
* B2. Xóa code đó đi (hoặc pull code lại từ git)
* B3. sau khi xóa check tìm kiếm google click vào còn bị sang link lạ ko (hoặc xem log nếu url đấy có trả về 200 hay 404).
lưu ý có thể bị chèn base64 vào code
