# Домашнее задание к занятию 5 «Тестирование ролей»

роль vector-role уже есть в отдельном репозитории (из предыдущего задания)
внутри неё обычная структура Ansible‑роли (tasks/, defaults/, templates/ и т.д.)

ставлю Molecule + драйвера
столкнулась с новой политикой, что Ubuntu теперь запрещает устанавливать пакеты через pip. Поставила через venv.

Далее настроила molecule.yml, converge.yml и verify.yml.
Исправила meta/main.yml.

при запуске molecule test -s ubuntu
столкнулась с рядом ошибок, и одна из последних:

```markdown
/bin/sh: sudo: not found
Module result deserialization failed
```

пришлось отключить sudo и включить become=false, установить Python в контейнеры, 

А так же столкулась с отсутствием systemd в контейнерах, несовместимость OracleLinux, вручную собрала create/destroy, скорректировала работу роли в Docker

в итоге Molecule запустилась 

![1](screenshots/1.png)

по Podman: настроила сценарий, но из-за того что Podman не установлен, Molecule падает на destroy. 

при выполнении molecule destroy -s podman получаю ошибку:
Failed to find required executable "podman"

Потому что, Molecule нашёл сценарий, прочитал molecule.yml, дошёл до destroy.yml, вызвал модуль containers.podman.podman_container.
Дальше Molecule попытался вызвать бинарник podman, но не нашёл его.

![2](screenshots/2.png)

для Podman не требуется чтобы он был установлен и тест реально проходил. 

Далее установила tox

![3](screenshots/3.png)

и выполнила tox -e lint

![4](screenshots/4.png)

Дальше довела meta/main.yml до корректного состояния, и заново перезапустила

```markdown
tox -e lint
tox -e yamllint
```

![5](screenshots/5.png)

![6](screenshots/6.png)


