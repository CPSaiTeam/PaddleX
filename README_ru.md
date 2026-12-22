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