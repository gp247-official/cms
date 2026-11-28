```
  _____  _____     ___  _  _   _____ 
 / ____|  __ \   |__ \| || | |___  |
| |  __| |__) |     ) | || |_   / / 
| | |_ |  ___/     / /|__   _| / /  
| |__| | |        / /_   | |  / /   
 \_____|_|       |____|  |_| /_/    
```

> 🌐 **Ngôn ngữ:** [🇬🇧 English](readme.md) · 🇻🇳 Tiếng Việt (hiện tại)

<p align="center">Mã nguồn CMS miễn phí được xây dựng bằng Laravel cho hệ thống website của bạn<br>
    <code><b>composer create-project gp247/cms my-site "^3.0"</b></code></p>


<p align="center">
<a href="https://packagist.org/packages/gp247/cms"><img src="https://poser.pugx.org/gp247/cms/d/total.svg" alt="Tổng số lượt tải"></a>
<a href="https://packagist.org/packages/gp247/cms"><img src="https://poser.pugx.org/gp247/cms/v/stable.svg" alt="Phiên bản ổn định mới nhất"></a>
<a href="https://packagist.org/packages/gp247/cms"><img src="https://poser.pugx.org/gp247/cms/license.svg" alt="Giấy phép"></a>
</p>

## Giới thiệu về GP247 CMS
- GP247 CMS giúp bạn dễ dàng xây dựng website cho doanh nghiệp của mình.
- GP247 CMS là một hệ thống hoàn chỉnh, kết hợp `GP247/front` và `GP247/core`.

**GP247 có thể làm gì?**

- Cung cấp giải pháp quản lý phân quyền mạnh mẽ và linh hoạt.
- Cung cấp API xác thực đồng bộ, tăng cường bảo mật API với các lớp bổ sung.
- Xây dựng và quản lý các Plugin/Template hoạt động trong hệ thống
- Hệ thống giám sát nhật ký truy cập toàn diện.
- Cập nhật liên tục các lỗ hổng bảo mật.
- Hỗ trợ đa ngôn ngữ, dễ dàng quản lý.
- GP247 là MIỄN PHÍ

**Và nhiều hơn nữa:**

- GP247 xây dựng một hệ sinh thái mở (plugin, template), giúp người dùng nhanh chóng xây dựng CMS, PMO, thương mại điện tử, v.v., theo nhu cầu của bạn.

## Core Laravel:

GP247 3.x

> Core Laravel framework 13.x
>
> Giao diện xây dựng bằng Tailwind CSS 4


## Cấu trúc website sử dụng GP247

    Website-folder/
    |
    ├── app
    │     └── GP247
    │           ├── Core(+) //Tùy chỉnh controller của Core
    │           ├── Helpers(+) //Tự động tải Helpers/*.php
    │           ├── Plugins(+) //Sử dụng `php artisan gp247:make-plugin --name=TenPlugin`
    │           ├── Front(+) //Tùy chỉnh controller của Front 
    │           └── Templates(+) //Sử dụng `php artisan gp247:make-template --name=TenTemplate`
    ├── public
    │     └── GP247
    │           ├── Core(+)
    │           ├── Plugins(+)
    │           └── Templates(+)
    ├── resources
    │            └── views/vendor
    │                           ├── gp247-admin(+) //Ghi đè view core
    │                           └── gp247-front-admin(+) //Ghi đè view front
    ├── vendor
    │     ├── gp247/core
    │     └── gp247/front
    └──...



## Hướng dẫn cài đặt nhanh

**Yêu cầu:** PHP 8.3 trở lên, Composer 2, MySQL hoặc MariaDB.

1. Kiểm tra Composer đang chạy bằng PHP nào:

   ```bash
   composer diagnose
   ```

   Dòng `PHP version` phải là **8.3 trở lên**.

   > ⚠️ Nếu PHP cũ hơn, Composer **không báo lỗi** mà lặng lẽ cài một bản CMS cũ không còn được hỗ trợ. Luôn giữ `"^3.0"` trong lệnh ở bước 2 để Composer báo lỗi rõ ràng thay vì cài nhầm.

2. Tạo dự án (thay `my-site` bằng tên thư mục bạn muốn):

   ```bash
   composer create-project gp247/cms my-site "^3.0"
   cd my-site
   ```

   Lệnh tự tạo file `.env` và `APP_KEY`.

3. Tạo một database trống, rồi mở file `.env` và sửa phần database cho khớp:

   ```env
   DB_CONNECTION=mysql
   DB_HOST=127.0.0.1
   DB_PORT=3306
   DB_DATABASE=ten_database
   DB_USERNAME=ten_dang_nhap
   DB_PASSWORD=mat_khau
   ```

4. Khởi tạo GP247 CMS:

   ```bash
   php artisan gp247:install
   ```

   Lệnh hỏi xác nhận, gõ `yes`. Khi xong, màn hình in ra đường dẫn trang quản trị và tài khoản đăng nhập.

5. Mở trình duyệt:

   | Trang | Địa chỉ | Đăng nhập |
   |---|---|---|
   | Website | `http://ten-mien-cua-ban` | — |
   | Quản trị | `http://ten-mien-cua-ban/gp247_admin` | `admin` / `admin` |

   > 🔑 **Đổi mật khẩu `admin` ngay sau lần đăng nhập đầu tiên.**

Kiểm tra cấu hình sau khi cài:

```bash
php artisan gp247:doctor
```


## Thông tin hữu ích:

**Xem phiên bản GP247**

>`php artisan gp247:info`

**Cập nhật GP247**

1. **Sao lưu** database và thư mục `app/GP247`, `public/GP247` trước khi cập nhật.
2. Tải mã nguồn mới:

   ```bash
   composer update gp247/core gp247/front
   ```

3. Áp dụng thay đổi lên site (an toàn, không xóa dữ liệu, không ghi đè bản dịch hay template bạn đã sửa):

   ```bash
   php artisan gp247:update
   ```

4. Kiểm tra lại:

   ```bash
   php artisan gp247:info
   ```

> ⚠️ Chỉ chạy `composer update` là **chưa đủ** — luôn chạy thêm bước 3.

Tùy chọn nâng cao (ghi đè bản dịch bằng `--overwrite-lang`, làm mới asset/view bằng `--publish=…`) có thể **ghi đè tùy biến của bạn** — đọc kỹ [Hướng dẫn cập nhật GP247](https://gp247.net/vi/docs/system/how-to-update-gp247.html) trước khi dùng.

**Tạo plugin:**

>`php artisan gp247:make-plugin  --name=TenPlugin`

Để tạo file zip plugin:

>`php artisan gp247:make-plugin  --name=TenPlugin --download=1`

**Tạo template:**

>`php artisan gp247:make-template  --name=TenTemplate`

Để tạo file zip template:

>`php artisan gp247:make-template  --name=TenTemplate --download=1`

## Tùy chỉnh


**Tùy chỉnh view admin**

Mỗi package publish view admin vào thư mục `views/vendor/<namespace>` riêng — chỉ publish tag bạn cần:

>`php artisan vendor:publish --tag=gp247:core-view` // -> views/vendor/gp247-admin

>`php artisan vendor:publish --tag=gp247:front-admin` // -> views/vendor/gp247-front-admin

**Tùy chỉnh template mặc định**

Template mặc định `GP247Front` được nạp **trực tiếp từ package**, nên file bạn chưa publish sẽ tự nhận bản mới khi cập nhật. Chỉ publish đúng file bạn cần sửa, ví dụ trang chủ:

>`php artisan gp247:template-publish GP247Front --file=screen/home.blade.php` // -> app/GP247/Templates/GP247Front/screen/home.blade.php

**Ghi đè các hàm gp247_xxx**

>Bước 1: Thêm danh sách các hàm muốn ghi đè vào mảng `config/gp247_functions_except.php`

>Bước 2: Tạo hàm mới trong thư mục `app/GP247/Helpers`, ví dụ `app/GP247/Helpers/myfunction.php`

**Ghi đè các file controller của gp247**

Bạn có thể ghi đè **bất kỳ** controller nào (kể cả API controller) trong `GP247/Core` và `GP247/Front` bằng cùng một cơ chế: tạo controller tương ứng trong `app/GP247/{Core|Front}`, **kế thừa (extend) controller gốc**, và thêm `App` vào đầu namespace gốc.

>Bước 1: Tạo file tương ứng trong `app/GP247/Core/...` (giữ nguyên sub-path và tên file như trong package gốc).

>Bước 2: Cho controller mới `extend` controller gốc từ `vendor/gp247/core/...`.

>Bước 3: Đổi namespace từ `GP247\Core\...` thành `App\GP247\Core\...` (chỉ thêm `App` vào đầu, giữ nguyên phần còn lại).

Cơ chế tương tự áp dụng cho `GP247\Front\*` (trở thành `App\GP247\Front\*`) và cho API controller (`GP247\Core\Api\Controllers` trở thành `App\GP247\Core\Api\Controllers`).

## Thêm route

Sử dụng các hằng số prefix và middleware `GP247_ADMIN_PREFIX`, `GP247_ADMIN_MIDDLEWARE` trong khai báo route.

Tham khảo: https://github.com/gp247-official/core/blob/master/src/routes.php



## Các biến môi trường trong file .env

**Nhanh chóng tắt GP247 và plugins**
> `GP247_ACTIVE=1` // Để tắt, đặt giá trị 0

**Tắt APIs**
> `GP247_API_MODE=1` // Để tắt, đặt giá trị 0

**Tiền tố bảng dữ liệu**
> `GP247_DB_PREFIX=gp247_` //Không thể thay đổi sau khi đã cài đặt gp247

**Tiền tố đường dẫn đến admin**
> `GP247_ADMIN_PREFIX=gp247_admin` 