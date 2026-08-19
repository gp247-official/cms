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
    <code><b>composer create-project gp247/cms</b></code></p>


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

GP247 2.x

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
- **Bước 1**: 

  Thực hiện lệnh: 
  >`composer create-project gp247/cms website-folder`

- **Bước 2**: Kiểm tra cấu hình trong file .env

  Đảm bảo thông tin cấu hình database và APP_KEY trong file .env đã đầy đủ.

  Nếu APP_KEY chưa được thiết lập, sử dụng lệnh sau để tạo: 
  >`php artisan key:generate`

- **Bước 3**: Cấu hình database
  
Mặc định, GP247 sử dụng mysql. Cấu hình sẽ được lưu trong file .env như sau:
```
  DB_CONNECTION=mysql
  DB_HOST=127.0.0.1
  DB_PORT=3306
  DB_DATABASE=gp247
  DB_USERNAME=root
  DB_PASSWORD=
```

  Nếu bạn muốn sử dụng sqlite để kiểm tra nhanh, vui lòng thay đổi connection trong file .env thành sqlite, và comment các dòng DB_HOST, DB_PORT, DB_DATABASE, DB_USERNAME, DB_PASSWORD.
  
```
    DB_CONNECTION=sqlite
    #DB_HOST=127.0.0.1
    #DB_PORT=3306
    #DB_DATABASE=gp247
    #DB_USERNAME=root
    #DB_PASSWORD=
```

- **Bước 4**: Cài đặt GP247 CMS

  Chạy lệnh: 
  >`php artisan cms:install`


## Thông tin hữu ích:

**Xem phiên bản GP247**

>`php artisan cms:info`

**Cập nhật gp247**

Cập nhật các package bằng lệnh: 

>`composer update gp247/core`

>`composer update gp247/front`

Sau đó chạy lệnh: 

>`php artisan cms:update`

> **Tùy chọn — cập nhật lại asset/view đã publish.** `composer update` và `cms:update` chỉ cập nhật code trong `vendor/`; các file đã copy sang `public/GP247` và `app/GP247` **không** bị ghi đè tự động. Nếu bản phát hành mới có CSS/JS biên dịch hoặc view/template mặc định mới, hãy publish lại với `--force` (thao tác này **ghi đè** các tùy chỉnh cục bộ tại đó — hãy sao lưu trước):
>
> `php artisan vendor:publish --tag=gp247:core-public --force`
>
> `php artisan vendor:publish --tag=gp247:front-public --force`
>
> `php artisan vendor:publish --tag=gp247:front-view --force`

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

>`php artisan vendor:publish --tag=gp247:front-view` // -> app/GP247/Templates/GP247Front

>`php artisan vendor:publish --tag=gp247:front-public` // -> public/GP247/Templates/GP247Front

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

Tham khảo: https://github.com/gp247net/core/blob/master/src/routes.php



## Các biến môi trường trong file .env

**Nhanh chóng tắt GP247 và plugins**
> `GP247_ACTIVE=1` // Để tắt, đặt giá trị 0

**Tắt APIs**
> `GP247_API_MODE=1` // Để tắt, đặt giá trị 0

**Tiền tố bảng dữ liệu**
> `GP247_DB_PREFIX=gp247_` //Không thể thay đổi sau khi đã cài đặt gp247

**Tiền tố đường dẫn đến admin**
> `GP247_ADMIN_PREFIX=gp247_admin` 