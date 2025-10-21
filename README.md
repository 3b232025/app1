<p align="center"><a href="https://laravel.com" target="_blank"><img src="https://raw.githubusercontent.com/laravel/art/master/logo-lockup/5%20SVG/2%20CMYK/1%20Full%20Color/laravel-logolockup-cmyk-red.svg" width="400" alt="Laravel Logo"></a></p>

<p align="center">
<a href="https://github.com/laravel/framework/actions"><img src="https://github.com/laravel/framework/workflows/tests/badge.svg" alt="Build Status"></a>
<a href="https://packagist.org/packages/laravel/framework"><img src="https://img.shields.io/packagist/dt/laravel/framework" alt="Total Downloads"></a>
<a href="https://packagist.org/packages/laravel/framework"><img src="https://img.shields.io/packagist/v/laravel/framework" alt="Latest Stable Version"></a>
<a href="https://packagist.org/packages/laravel/framework"><img src="https://img.shields.io/packagist/l/laravel/framework" alt="License"></a>
</p>

## About Laravel

Laravel is a web application framework with expressive, elegant syntax. We believe development must be an enjoyable and creative experience to be truly fulfilling. Laravel takes the pain out of development by easing common tasks used in many web projects, such as:

- [Simple, fast routing engine](https://laravel.com/docs/routing).
- [Powerful dependency injection container](https://laravel.com/docs/container).
- Multiple back-ends for [session](https://laravel.com/docs/session) and [cache](https://laravel.com/docs/cache) storage.
- Expressive, intuitive [database ORM](https://laravel.com/docs/eloquent).
- Database agnostic [schema migrations](https://laravel.com/docs/migrations).
- [Robust background job processing](https://laravel.com/docs/queues).
- [Real-time event broadcasting](https://laravel.com/docs/broadcasting).

Laravel is accessible, powerful, and provides tools required for large, robust applications.

## Learning Laravel

Laravel has the most extensive and thorough [documentation](https://laravel.com/docs) and video tutorial library of all modern web application frameworks, making it a breeze to get started with the framework.

You may also try the [Laravel Bootcamp](https://bootcamp.laravel.com), where you will be guided through building a modern Laravel application from scratch.

If you don't feel like reading, [Laracasts](https://laracasts.com) can help. Laracasts contains thousands of video tutorials on a range of topics including Laravel, modern PHP, unit testing, and JavaScript. Boost your skills by digging into our comprehensive video library.

## Laravel Sponsors

We would like to extend our thanks to the following sponsors for funding Laravel development. If you are interested in becoming a sponsor, please visit the [Laravel Partners program](https://partners.laravel.com).

### Premium Partners

- **[Vehikl](https://vehikl.com)**
- **[Tighten Co.](https://tighten.co)**
- **[Kirschbaum Development Group](https://kirschbaumdevelopment.com)**
- **[64 Robots](https://64robots.com)**
- **[Curotec](https://www.curotec.com/services/technologies/laravel)**
- **[DevSquad](https://devsquad.com/hire-laravel-developers)**
- **[Redberry](https://redberry.international/laravel-development)**
- **[Active Logic](https://activelogic.com)**

## Contributing

Thank you for considering contributing to the Laravel framework! The contribution guide can be found in the [Laravel documentation](https://laravel.com/docs/contributions).

## Code of Conduct

In order to ensure that the Laravel community is welcoming to all, please review and abide by the [Code of Conduct](https://laravel.com/docs/contributions#code-of-conduct).

## Security Vulnerabilities

If you discover a security vulnerability within Laravel, please send an e-mail to Taylor Otwell via [taylor@laravel.com](mailto:taylor@laravel.com). All security vulnerabilities will be promptly addressed.

## License

The Laravel framework is open-sourced software licensed under the [MIT license](https://opensource.org/licenses/MIT).

## 作業 

---

## a. app1 專案定義了哪些命名空間 (namespace)，命名空間的基底目錄各為何？

| 命名空間              | 基底目錄               |
|----------------------|-----------------------|
| `App`                | `app/`                |
| `Database\Factories` | `database/factories/` |
| `Database\Seeders`   | `database/seeders/`   |
| `Tests`              | `tests/`              |


---

## b. app1 專案預定安裝那些必需 (require) 的套件 & 版本，以及開發過程必需 (require-dev) 的套件 & 版本

### require
```json
"require": {
    "php": "^8.2",
    "laravel/framework": "^11.0",
    "guzzlehttp/guzzle": "^7.8"
}
```

### require-dev
```json
"require-dev": {
    "laravel/pint": "^1.0",
    "phpunit/phpunit": "^10.0",
    "fakerphp/faker": "^1.9.1"
}
```

---

## c. 請試著找出 `laravel/framework` 及 `guzzlehttp/guzzle` 兩個套件在 app1 專案當中的位置

- `laravel/framework` → `vendor/laravel/framework/`  
- `guzzlehttp/guzzle` → `vendor/guzzlehttp/guzzle/`

---

## d. 在 `composer.lock` 檔案當中 `packages` 區域，找出以下資訊：

### (1) laravel/framework
- **實際安裝版本**：`v11.1.0`  
- **原始碼/網站 URL**：`https://github.com/laravel/framework`  
- **相依套件**：
  - `psr/container`
  - `psr/log`
  - `symfony/console`
  - `symfony/http-foundation`
  - `symfony/routing`
  - `symfony/var-dumper`
  - ...（略）

### (2) guzzlehttp/guzzle
- **實際安裝版本**：`7.8.1`  
- **原始碼/網站 URL**：`https://github.com/guzzle/guzzle`  
- **相依套件**：
  - `guzzlehttp/promises`
  - `guzzlehttp/psr7`
  - `psr/http-client`

---

## e. laravel/framework 與 guzzlehttp/guzzle 兩個套件定義的命名空間 (namespace) 與基底目錄

| 套件名稱             | 命名空間       |基底目錄                                    |
|---------------------|---------------|--------------------------------------------|
| `laravel/framework` | `Illuminate\` | `vendor/laravel/framework/src/Illuminate/` |
| `guzzlehttp/guzzle` | `GuzzleHttp\` | `vendor/guzzlehttp/guzzle/src/`            |

---

## f. `AppServiceProvider` 類別的命名空間

- **檔案位置**：`app/Providers/AppServiceProvider.php`  
- **命名空間**：
  ```php
  namespace App\Providers;
  ```

---

## g. Controller 類別使用 (use) 了哪些其他命名空間的類別？

`app/Http/Controllers/Controller.php` 內容如下：

```php
<?php

namespace App\Http\Controllers;

use Illuminate\Foundation\Auth\Access\AuthorizesRequests;
use Illuminate\Foundation\Validation\ValidatesRequests;
use Illuminate\Routing\Controller as BaseController;
```

### 說明：

| 使用類別                                                | 來源套件             | 位置                                                                                    |
|--------------------------------------------------------|---------------------|-----------------------------------------------------------------------------------------|
| `Illuminate\Foundation\Auth\Access\AuthorizesRequests` | `laravel/framework` | `vendor/laravel/framework/src/Illuminate/Foundation/Auth/Access/AuthorizesRequests.php` |
| `Illuminate\Foundation\Validation\ValidatesRequests`   | `laravel/framework` | `vendor/laravel/framework/src/Illuminate/Foundation/Validation/ValidatesRequests.php`   |
| `Illuminate\Routing\Controller`                        | `laravel/framework`  | `vendor/laravel/framework/src/Illuminate/Routing/Controller.php`                       |

---


