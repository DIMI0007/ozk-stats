# Установка OZK Stats в OBS Studio 33 (Windows x64)

1. Скачайте **OZKStats-1.1.8-OBS33-Windows-x64** из [последней успешной сборки](https://github.com/DIMI0007/ozk-stats/actions/workflows/build-windows.yml) и распакуйте архив.
2. Полностью закройте OBS. При обновлении сохраните копию прежней папки `stream-stats`.
3. Скопируйте папку `stream-stats` из архива:
   - Обычная OBS или OBS из Steam: в `C:\ProgramData\obs-studio\plugins\` (можно открыть через Win+R).
   - Portable OBS: в `plugins\` внутри папки OBS, рядом с `bin` и `data`. Это также относится к запуску с `--portable`.
   Если `plugins` отсутствует, создайте её. При обновлении замените старую папку целиком.
4. Проверьте путь `plugins\stream-stats\stream-stats.dll`. Лишней папки с названием архива между `plugins` и `stream-stats` быть не должно.
5. Запустите OBS и откройте **Док-панели → OZK Stats**. Панель можно перемещать и менять в размере.

Если панели нет, откройте **Справка → Файлы журнала → Просмотреть текущий журнал** и найдите `stream-stats` или `Failed to load`. Пришлите соответствующие строки вместе с версией OBS и конечным путём DLL. Если Windows CodeIntegrity сообщает `An Application Control policy has blocked this file`, система заблокировала неподписанную DLL. Не отключайте защиту ради проверки.
