# git-practice-09.02.07

![CI Status](https://github.com/sanek07dru-coder/git-practice-09.02.07/actions/workflows/ci.yml/badge.svg)

Практическая работа по системе контроля версий Git и платформе GitHub (специальность 09.02.07).

## Функциональность проекта
Класс `Calculator` (`Calculator.cs`) реализует базовые арифметические операции:
- `Add(int a, int b)` — сложение двух чисел;
- `Multiply(int a, int b)` — умножение двух чисел;
- `Divide(int a, int b)` — деление с проверкой деления на ноль (`DivideByZeroException`).

## Основные этапы работы
1. **Настройка окружения и SSH:** конфигурация `user.name`, `user.email` и аутентификация по SSH-ключу.
2. **Ветвление и конфликты:** разработка в ветках `feature/calculator` и `feature/calculator-advanced` с последующим ручным разрешением конфликта слияния в `main`.
3. **Issues и Pull Requests:** постановка задачи `#1`, разработка в ветке `feature/division-#1`, проведение Code Review и автоматическое закрытие Issue через `Closes #1`.
4. **CI/CD и релизы:** настройка GitHub Actions (`.github/workflows/ci.yml`) и публикация релиза `v1.0.0`.
5. **Продвинутый Git:** работа через Fork (`sanek07dru-coder/Calculator`), выборочный перенос коммитов (`git cherry-pick`) и интерактивный `git rebase`.
