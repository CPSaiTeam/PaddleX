# Fork PaddleX


## Инструкция обновление fork PaddleX

### Шаг 1: обновляем чистый main без создания merge-коммитов

git checkout release/3.7
git fetch upstream
git merge --ff-only upstream/release/3.7
git push origin release/3.7

### Шаг 2: переносим свои коммиты поверх свежего main

git checkout custom-fixes
git rebase release/3.7

### Отправляем переписанную историю в форк (безопасный force-push)

git push --force-with-lease origin custom-fixes

### Важный нюанс при сборке из форка

В setup.py у PaddleX включена автоматическая генерация версии из Git (use_scm_version=True). 
Описывать tag так: 
'''bash
    git tag v3.7.1.dev1
    git push origin v3.7.1.dev1
'''