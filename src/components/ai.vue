<template>
  <div class="min-h-screen bg-slate-50 font-sans text-slate-900 antialiased">
    
    <!-- 1. ШАПКА (Header) -->
    <header class="sticky top-0 z-50 border-b border-slate-200 bg-white/95 backdrop-blur">
      <div class="mx-auto flex max-w-7xl items-center justify-between px-4 py-3 sm:px-6 lg:px-8">
        
        <!-- Логотип -->
        <div class="flex items-center gap-2">
          <span class="text-2xl font-black tracking-tight text-indigo-600">BOOK</span>
          <span class="rounded bg-indigo-600 px-1.5 py-0.5 text-xs font-bold text-white">PLAY</span>
        </div>

        <!-- Поиск (скрыт на мобильных, виден от md) -->
        <div class="hidden max-w-md flex-1 px-8 md:block">
          <div class="relative">
            <input 
              type="text" 
              placeholder="Поиск книг, авторов, историй..." 
              class="w-full rounded-full border border-slate-200 bg-slate-50 py-2 pl-10 pr-4 text-sm outline-none transition focus:border-indigo-500 focus:bg-white focus:ring-2 focus:ring-indigo-100"
            />
            <span class="absolute left-3.5 top-2.5 text-slate-400">🔍</span>
          </div>
        </div>

        <!-- Навигация (десктоп) -->
        <nav class="hidden items-center gap-6 lg:flex">
          <a href="#" class="font-medium text-indigo-600">Магазин</a>
          <a href="#" class="font-medium text-slate-600 transition hover:text-indigo-600">Истории</a>
          <a href="#" class="font-medium text-slate-600 transition hover:text-indigo-600">Моя полка</a>
        </nav>

        <!-- Профиль и Корзина -->
        <div class="flex items-center gap-4">
          <button class="relative p-2 text-slate-600 transition hover:text-indigo-600">
            <span class="text-xl">🛒</span>
            <span class="absolute right-0 top-0 flex h-4 w-4 items-center justify-center rounded-full bg-rose-500 text-[10px] font-bold text-white">
              {{ cartCount }}
            </span>
          </button>
          <button class="flex h-9 w-9 items-center justify-center rounded-full bg-slate-200 font-semibold text-slate-700 transition hover:bg-indigo-100 hover:text-indigo-600">
            АП
          </button>
        </div>

      </div>

      <!-- Мобильная навигация (нижний бар или таб-бар для удобства на смартфонах) -->
      <nav class="flex justify-around border-t border-slate-100 bg-white py-2 text-xs font-medium text-slate-600 lg:hidden">
        <a href="#" class="flex flex-col items-center gap-0.5 text-indigo-600"><span>🛍️</span>Магазин</a>
        <a href="#" class="flex flex-col items-center gap-0.5"><span>✨</span>Истории</a>
        <a href="#" class="flex flex-col items-center gap-0.5"><span>📚</span>Полка</a>
        <a href="#" class="flex flex-col items-center gap-0.5"><span>🔍</span>Поиск</a>
      </nav>
    </header>

    <!-- 2. ГЛАВНЫЙ БАННЕР (Hero Section) -->
    <section class="relative overflow-hidden bg-gradient-to-br from-indigo-900 via-indigo-950 to-slate-900 py-16 text-white sm:py-24">
      <div class="absolute inset-0 opacity-10 bg-[radial-gradient(#fff_1px,transparent_1px)] [background-size:16px_16px]"></div>
      <div class="relative mx-auto max-w-7xl px-4 text-center sm:px-6 lg:px-8">
        <h1 class="text-4xl font-extrabold tracking-tight sm:text-5xl lg:text-6xl">
          Вселенная книг и <span class="bg-gradient-to-r from-amber-400 to-rose-400 bg-clip-text text-transparent">интерактивных миров</span>
        </h1>
        <p class="mx-auto mt-6 max-w-2xl text-lg text-indigo-200/90 sm:text-xl">
          Покупайте бестселлеры или управляйте сюжетом в визуальных новеллах, где каждый выбор меняет финал.
        </p>
        <div class="mt-10 flex flex-col justify-center gap-4 sm:flex-row">
          <a href="#store" class="inline-flex items-center justify-center rounded-xl bg-indigo-600 px-8 py-3.5 text-base font-semibold text-white shadow-lg shadow-indigo-600/30 transition hover:bg-indigo-500 hover:shadow-indigo-500/40">
            Каталог книг
          </a>
          <a href="#stories" class="inline-flex items-center justify-center rounded-xl bg-white/10 px-8 py-3.5 text-base font-semibold text-white backdrop-blur transition hover:bg-white/20">
            Читать истории
          </a>
        </div>
      </div>
    </section>

    <main class="mx-auto max-w-7xl px-4 py-12 sm:px-6 lg:px-8">
      
      <!-- 3. СЕТКА МАГАЗИНА (Book Store Grid) -->
      <section id="store" class="mb-16 scroll-mt-20">
        <div class="mb-8 flex items-center justify-between">
          <div>
            <h2 class="text-2xl font-bold tracking-tight text-slate-900 sm:text-3xl">Книжный магазин</h2>
            <p class="mt-1 text-sm text-slate-500">Популярные новинки и мировые бестселлеры</p>
          </div>
          <a href="#" class="text-sm font-semibold text-indigo-600 hover:text-indigo-500">См. все →</a>
        </div>

        <div class="grid grid-cols-2 gap-x-4 gap-y-8 sm:grid-cols-3 md:grid-cols-4 lg:grid-cols-5">
          <article v-for="book in books" :key="book.id" class="group flex flex-col justify-between">
            <div>
              <!-- Обложка -->
              <div class="relative overflow-hidden rounded-xl bg-slate-100 shadow-sm transition group-hover:shadow-md">
                <img :src="book.cover" :alt="book.title" class="aspect-[3/4] w-full object-cover object-center transition duration-300 group-hover:scale-105" />
                <span class="absolute right-2 top-2 rounded-md bg-white/90 px-1.5 py-0.5 text-xs font-bold text-amber-600 shadow-sm backdrop-blur">
                  ★ {{ book.rating }}
                </span>
              </div>
              <!-- Метаданные -->
              <h3 class="mt-3 font-semibold text-slate-800 line-clamp-1 group-hover:text-indigo-600">
                {{ book.title }}
              </h3>
              <p class="text-xs text-slate-500">{{ book.author }}</p>
            </div>
            <!-- Цена и Покупка -->
            <div class="mt-3 flex items-center justify-between gap-2">
              <span class="text-base font-bold text-slate-900">{{ book.price }} ₽</span>
              <button 
                @click="addToCart"
                class="rounded-lg bg-indigo-50 px-3 py-1.5 text-xs font-semibold text-indigo-600 transition hover:bg-indigo-600 hover:text-white"
              >
                Купить
              </button>
            </div>
          </article>
        </div>
      </section>

      <!-- 4. СЕТКА ИСТОРИЙ (Stories Grid) -->
      <section id="stories" class="scroll-mt-20">
        <div class="mb-8 flex items-center justify-between">
          <div>
            <h2 class="text-2xl font-bold tracking-tight text-slate-900 sm:text-3xl">Интерактивные истории</h2>
            <p class="mt-1 text-sm text-slate-500">Выбирай свой путь и влияй на развитие сюжета</p>
          </div>
          <a href="#" class="text-sm font-semibold text-indigo-600 hover:text-indigo-500">См. все →</a>
        </div>

        <div class="grid grid-cols-1 gap-6 sm:grid-cols-2 lg:grid-cols-3">
          <article v-for="story in stories" :key="story.id" class="flex overflow-hidden rounded-2xl border border-slate-100 bg-white shadow-sm transition hover:shadow-md">
            <!-- Обложка -->
            <div class="w-1/3 min-w-[110px] shrink-0">
              <img :src="story.cover" :alt="story.title" class="h-full w-full object-cover" />
            </div>
            <!-- Контент -->
            <div class="flex flex-1 flex-col justify-between p-4">
              <div>
                <!-- Теги -->
                <div class="flex flex-wrap gap-1">
                  <span v-for="tag in story.tags" :key="tag" class="rounded-md bg-slate-100 px-2 py-0.5 text-[10px] font-medium text-slate-600">
                    {{ tag }}
                  </span>
                </div>
                <h3 class="mt-2 font-bold text-slate-900 line-clamp-2">
                  {{ story.title }}
                </h3>
                <p class="mt-1 text-xs text-slate-500">Chapters: {{ story.chaptersCount }}</p>
              </div>
              <!-- Действие -->
              <div class="mt-4">
                <button class="w-full rounded-xl bg-gradient-to-r from-amber-500 to-rose-500 py-2 text-center text-xs font-bold text-white shadow-sm transition hover:brightness-105">
                  Начать чтение
                </button>
              </div>
            </div>
          </article>
        </div>
      </section>

    </main>

    <!-- Подвал (Footer) -->
    <footer class="mt-24 border-t border-slate-200 bg-white py-8 text-center text-sm text-slate-500">
      <p>© 2026 BOOKPLAY. Все права защищены.</p>
    </footer>
  </div>
</template>

<script setup>
import { ref } from 'vue'

// Состояние корзины
const cartCount = ref(0)

const addToCart = () => {
  cartCount.value++
}

// Тестовые данные для магазина книг
const books = ([
  {
    id: 1,
    title: 'Искусство выбора',
    author: 'Шина Айенгар',
    price: 649,
    rating: 4.8,
    cover: 'https://unsplash.com'
  },
  {
    id: 2,
    title: 'Тайны космоса',
    author: 'Нил Деграсс Тайсон',
    price: 799,
    rating: 4.9,
    cover: 'https://unsplash.com'
  },
  {
    id: 3,
    title: 'Цифровой минимализм',
    author: 'Кэл Ньюпорт',
    price: 530,
    rating: 4.5,
    cover: 'https://unsplash.com'
  },
  {
    id: 4,
    title: 'Путь художника',
    author: 'Джулия Кэмерон',
    price: 850,
    rating: 4.7,
    cover: 'https://unsplash.com'
  },
  {
    id: 5,
    title: 'Дизайн привычек',
    author: 'Нир Эяль',
    price: 590,
    rating: 4.6,
    cover: 'https://unsplash.com'
  }
])

// Тестовые данные для интерактивных историй
const stories = ref([
  {
    id: 1,
    title: 'Затмение Нео-Токио',
    tags: ['Киберпанк', 'Детектив'],
    chaptersCount: 12,
    cover: 'https://unsplash.com'
  },
  {
    id: 2,
    title: 'Хранители Древних Руин',
    tags: ['Фэнтези', 'Приключения'],
    chaptersCount: 24,
    cover: 'https://unsplash.com'
  },
  {
    id: 3,
    title: 'Любовь между строк',
    tags: ['Романтика', 'Драма'],
    chaptersCount: 8,
    cover: 'https://unsplash.com'
  }
])
</script>