# Как включить вход по почте и паролю (Supabase, бесплатно)

Сейчас на сайте уже работает вход по имени: каждый ученик создаёт свой профиль (можно с PIN-кодом), и у каждого свой прогресс. Но профили хранятся в браузере, то есть на одном компьютере или телефоне.

Если нужно, чтобы ученик входил с **любого устройства** по почте и паролю, нужен бесплатный сервис Supabase. Настройка занимает около 10 минут. Делайте по одному шагу.

## Шаг 1. Регистрация
1. Откройте https://supabase.com/dashboard/sign-up
2. Зарегистрируйтесь (проще всего кнопкой **Continue with GitHub**).

## Шаг 2. Создать проект
1. Нажмите **New project**.
2. **Name:** `korean-sakura`
3. **Database Password:** нажмите **Generate a password** (запоминать его не нужно).
4. **Region:** выберите ближайший (например, *Central EU (Frankfurt)*).
5. Нажмите **Create new project** и подождите 1–2 минуты.

## Шаг 3. Создать таблицу для прогресса
1. Слева нажмите **SQL Editor**.
2. Скопируйте текст ниже целиком, вставьте в окно и нажмите **Run**.

```sql
create table if not exists public.progress (
  user_id uuid primary key references auth.users on delete cascade,
  data jsonb not null default '{}'::jsonb,
  updated_at timestamptz not null default now()
);
alter table public.progress enable row level security;
create policy "own progress read"   on public.progress for select using (auth.uid() = user_id);
create policy "own progress insert" on public.progress for insert with check (auth.uid() = user_id);
create policy "own progress update" on public.progress for update using (auth.uid() = user_id);
```

Должна появиться надпись *Success*. Эти правила означают, что каждый ученик видит только свой прогресс.

## Шаг 4. Указать адрес сайта
1. Слева: **Authentication** → **URL Configuration**.
2. В поле **Site URL** вставьте: `https://gulya90nurgalieva-blip.github.io/korean-sakura/`
3. Нажмите **Save**.

## Шаг 5. Прислать Claude два значения
1. Слева: **Project Settings** (шестерёнка) → **API** (или **Data API** и **API Keys**).
2. Скопируйте **Project URL** (выглядит как `https://abcd1234.supabase.co`).
3. Скопируйте ключ **anon public** (длинная строка, начинается с `eyJ`) или **publishable key** (начинается с `sb_publishable_`).
4. Пришлите оба значения в чат. Их можно показывать: это открытые ключи, они защищены правилами из шага 3.

**Не присылайте** ключ `service_role` / `secret`: он секретный.

После этого Claude вставит их в сайт, и на экране входа появятся кнопки «Войти» и «Зарегистрироваться» по почте.
