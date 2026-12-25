# Техническая карта Playlio

Корень исходников — `D:\Git\playlio`. Пути ниже указаны относительно него. Срез на 25.12.2026.

## Состав решения

| Путь | Что искать |
| --- | --- |
| `src/playlio.sln` | Решение .NET |
| `src/Playlio.Web` | ASP.NET Core, Razor Pages, API |
| `src/Playlio.ApiContract` | Контракты API |
| `src/Playlio.ApiContract.Mobile` | Контракты мобильного клиента |
| `src/Playlio.Mobile` | .NET MAUI, XAML, Views, ViewModels, Services, i18n |
| `src/Playlio.Web.Tests` | Автоматизированные тесты веб-проекта |
| `amvera.yml`, `playlio-web.Dockerfile`, `src/Dockerfile` | Конфигурация сборки и развёртывания |

## Навигация внутри src/Playlio.Web

- Главная страница — `Pages/Index.cshtml`. Общая разметка — `Pages/Shared/_Layout.cshtml`. Статические ресурсы — `wwwroot`. При работе с лендингом начинать здесь.
- Тарифы — `Pages/Tariffs.cshtml` и `Pages/TariffData.cs`. Сравнивать отображаемые и заданные в классе значения.
- Кабинет — `Areas/Management/Pages`. Спектакли находятся в `Plays`, показы в `Events`, площадки в `Venues`.
- Каналы — `Areas/Vk` и `Areas/Max`. Данные событий и продажи искать также в `Services/EventService.cs` и `Services/EventSellingInfo.cs`.
- API — `Api/v1`, `Api/RequestHandlers`, `Api/Dto`, `Api/Mappers`. Перед изменением ответа проверить контракты и клиентов.
- Данные — `Data`, `Models`, `Migrations`. Регистрация компонентов — `Program.cs`.

## Стек и проверка

Веб-проект ориентирован на .NET 10. В общем шаблоне подключены Bootstrap и HTMX. В зависимостях есть EF Core, Npgsql для PostgreSQL, HybridCache, Redis, Magick.NET, Serilog и NSwag. Активные сервисы зависят от окружения.

Команды для задач разработки из корня исходников при настроенном окружении и установленном .NET SDK 10.

```powershell
dotnet watch --project .\src\Playlio.Web\Playlio.Web.csproj
dotnet test .\src\Playlio.Web.Tests
```

По Readme проекта локальный адрес — `http://localhost:5124`, документация API — `/swagger` и `/redoc`. Проверить фактический порт по журналу запуска. Параметры разработки VK хранятся в User Secrets. Для MAX в Readme указан маршрут `/max/{companyId}`.

При подготовке базы знаний сборка и тесты не запускались. Для обновления документации запуск приложения обычно не требуется.
