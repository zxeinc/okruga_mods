# Округа — актуальная сборка модов

Minecraft Java Edition **26.4.1**, Fabric Loader **0.20.1**, Java **25**.

В этой папке один рабочий JAR на каждый мод. `build.json` задаёт точную версию игры и загрузчика для OLauncher Flash, URL, размеры и SHA-512 всех JAR. Локальный рабочий каталог — `D:\serv\okruga_mods`; репозиторий `zxeinc/okruga_mods` (ветка `main`) — его зеркало.

## Состав на 28.12.2026

| Мод | Версия | Статус |
|---|---|---|
| Fabric API | 0.170.1+26.4.1 | [Обновлён](https://modrinth.com/mod/fabric-api/version/PBs6hru1) |
| Mod Menu | 22.0.0-rc.3 | [Обновлён](https://modrinth.com/mod/modmenu/version/YGfRZrvk) |
| Simple Voice Chat | 2.6.28+26.4.1 | [Обновлён](https://modrinth.com/mod/simple-voice-chat/version/yAnufIxa) |
| Sound Physics Remastered | 1.5.5+26.4.1 | [Обновлён](https://modrinth.com/mod/sound-physics-remastered/version/7Btn3DqG) |
| Okruga Media | 0.1.4 | Самописный, цель 26.4.1 |
| Okruga Tweaks | 0.1.1 | Самописный, цель 26.4.1 |
| Okruga Villagers Overhaul | 0.1.1 | Самописный, цель 26.4.1 |
| Cloth Config API | 26.4.173 | [Поддерживает 26.4.1](https://modrinth.com/mod/cloth-config/version/FFM7lJli) |
| Emotecraft | 3.6.0-b.build.182 | [Поддерживает 26.4.1](https://modrinth.com/mod/emotecraft/version/T9OIqPwN) |
| FSit | 3.1.0-alpha.2+mc26.4 | [Поддерживает 26.4.1](https://modrinth.com/mod/fsit/version/dF43O4ib) |
| Not Enough Animations | 1.12.8 | [Поддерживает 26.4.1](https://modrinth.com/mod/not-enough-animations/version/I7yBq24r) |
| Sodium | 0.9.4+mc26.4 | [Поддерживает 26.4.1](https://modrinth.com/mod/sodium/version/Q5eO2uNw) |
| Voice Chat Interaction | 1.0.8+26.4 | [Поддерживает 26.4.1](https://modrinth.com/mod/voice-chat-interaction/version/id4m1kJs) |
| Config Search | 1.1.1 | [Последний доступный для 26.4](https://modrinth.com/mod/config-search/version/nUsFfOJL), метаданные `~26.4`; клиент не проверен |
| Player Animation Library | 1.3.1+mc.26.x | [Последний доступный для 26.4](https://modrinth.com/mod/ha1mEyJS/version/akwsPdPB), метаданные `>=26.1`; серверная инициализация пройдена |
| Borrowed Echo | 1.0.5+fabric26.4 | [Последний доступный для 26.4](https://modrinth.com/mod/borrowed-echo/version/fHfar2Uz), метаданные `~26.4`; серверная инициализация пройдена |

## Проверка

Все 16 JAR имеют уникальные Fabric mod ID. Fabric API сверён с SHA-256 из `fabric-dev/versions.json`. На отдельном тестовом сервере Fabric 0.20.1/Minecraft 26.4.1 разрешил зависимости и инициализировал серверные моды, включая интеграции Voice Chat. Остановился на проверке EULA без запуска мира. Полноценный запуск клиента и игровые сценарии не проверены. Имя JAR с `26.4` само по себе не означает несовместимость с 26.4.1.

## Обновление

После каждого успешного `build` самописного мода его новый JAR сразу попадает в эту папку с заменой предыдущей версии по mod ID. При сборке через `fabric-dev/Invoke-FabricGradle.ps1` это происходит автоматически. После прямой Gradle-сборки из корня `D:\serv` выполните:

```powershell
./fabric-dev/Publish-OkrugaMod.ps1 -Project ./mods/OkrugaTweaks
```

После замены сторонних модов удалите только устаревшие JAR и выполните:

```powershell
./fabric-dev/Update-OkrugaPackManifest.ps1
```

Публикуйте единый комплект в `main` командой `./fabric-dev/Push-OkrugaPack.ps1` из `D:\serv` (нужны доступ к GitHub и право записи). Скрипт сверяет набор и хеши, удаляет заменённые JAR и публикует одним обычным коммитом без force push. Не оставляйте старые версии, исходники или dev-JAR. Проверяйте зависимости и актуальность манифеста. Сборка включает клиентские и серверные моды; Fabric Loader пропускает JAR с `environment: client` на dedicated server. Сами Fabric Loader и Java в папку модов не кладутся.
