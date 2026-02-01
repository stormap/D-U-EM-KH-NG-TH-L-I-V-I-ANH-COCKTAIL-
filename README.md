# Cocktail (Cocktail)

Đây là một **tiện ích mở rộng Frontend cho SillyTavern**, hợp nhất ba plugin tối ưu hóa sau đây thành một:

* `st-startup-optimizer` (Tối ưu hóa tải khởi động)
* `st-chat-render-optimizer` (Tối ưu hóa hiển thị trò chuyện)
* `st-regex-refresh-optimizer` (Tối ưu hóa làm mới Regex)

Tiện ích này được triển khai theo cách **điểm nhập `index.js` + các tệp mô-đun độc lập trong `modules/**`: ba mô-đun không phụ thuộc lẫn nhau, thuận tiện cho bạn tháo lắp/thay thế theo nhu cầu sau này.

## Cài đặt (Không cần biên dịch)

Sao chép toàn bộ thư mục `cocktail/` vào SillyTavern của bạn:

`SillyTavern/public/scripts/extensions/third-party/cocktail/`

Đảm bảo trong thư mục có ít nhất:

* `manifest.json`
* `index.js`
* `modules/`
* `style.css`

Sau đó tại giao diện SillyTavern: **Tiện ích mở rộng (Extensions) → Bật** `Cocktail`.

## Bảng cài đặt (Tùy chọn)

Sau khi bật, một bảng **Cocktail** sẽ được chèn vào "Cài đặt tiện ích mở rộng", bên trong bao gồm 3 **bảng con HTML tùy chỉnh**:

* Tối ưu hóa tải khởi động
* Tối ưu hóa hiển thị trò chuyện
* Tối ưu hóa làm mới Regex

Ba mô-đun không còn đăng ký bảng điều khiển độc lập riêng lẻ nữa; thay vào đó, chúng được đăng ký vào bảng Cocktail thông qua trình đăng ký thống nhất do `core/subpanels.js` cung cấp.

## Cách "tách rời/chỉ giữ lại một mục"

Chỉnh sửa `index.js`, xóa dòng `import` tương ứng, và xóa tệp mô-đun tương ứng trong `modules/` là được.