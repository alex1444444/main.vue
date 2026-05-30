<script>
import 'bootstrap/dist/css/bootstrap.min.css'
import 'bootstrap/dist/js/bootstrap.bundle.min.js' 

export default {
  data() {
    return {
      books: [
        { id: 1, title: 'Лунный наследник', author: 'МАРА ВЕЛЛОС', series: 'Хроники Эльриана', status: 'отлично', price: '540 ₽' },
        { id: 2, title: 'Пепел белых цветов', author: 'СОФИЯ РЭЙН', series: 'Одиночный роман', status: 'великолепно', price: '570 ₽' },
        { id: 3, title: 'Тот, кто слышит тишину', author: 'ДАНИИЛ КРАМЕР', series: 'Мистический детектив', status: 'хорошо', price: '490 ₽' },
        { id: 4, title: 'Корона из шипов', author: 'АМИРА САИДОВА', series: 'Темное фэнтези', status: 'отлично', price: '610 ₽' },
        { id: 5, title: 'Песок забытых клятв', author: 'РИНАТ ХАЛИД', series: 'Восточные мифы', status: 'хорошо', price: '530 ₽' },
        { id: 6, title: 'Шепот ворона', author: 'ЕКАТЕРИНА МОРИ', series: 'Готика', status: 'отлично', price: '580 ₽' },
        { id: 7, title: 'Лунный наследник (Часть 2)', author: 'МАРА ВЕЛЛОС', series: 'Хроники Эльриана', status: 'анонс', price: '—'  },
        { id: 8, title: 'Корона из шипов (Часть 2)', author: 'АМИРА САИДОВА', series: 'Темное фэнтези', status: 'анонс', price: '—' }
      ]
    }
  },
  methods: {
    toggleLike(index) {
      this.books[index].isLiked = !this.books[index].isLiked
    }
  }
}
</script>

<template>

  <div class="vanilla-bg-wrapper py-5">
    <div class="container">
      

      <div class="row g-4 justify-content-center">
        <div 
          v-for="(book, index) in books" 
          :key="book.id" 
          class="col-12 col-sm-6 col-md-4 col-lg-3 d-flex justify-content-center"
        >
          
          <div class="card book-card border-0 shadow-sm position-relative" style="width: 250px; border-radius: 12px; overflow: hidden;">
            
            


            
            <div class="p-3 bg-light bg-opacity-50 d-flex align-items-center justify-content-center" style="height: 300px; border-radius: 12px 12px 0 0;">
              <img src="@/assets/image.png" class="img-fluid rounded shadow-sm" style="max-height: 100%; object-fit: contain;">
            </div>

            
            <div class="card-body p-3 pt-2">
              <h5 class="card-title fw-bold text-dark mb-1 text-truncate" style="font-size: 1rem; line-height: 1.3;">
                {{ book.title }}
              </h5>
              
              <p class="card-text text-muted mb-2" style="font-size: 0.9rem;">
                {{ book.author }}
              </p>

              
              <div class="d-flex flex-wrap align-items-center gap-2 mb-3" style="font-size: 0.8rem;">
                <span class="bg-white bg-opacity-75 text-secondary px-2 py-1 rounded d-flex align-items-center gap-1 text-truncate" style="max-width: 120px;">
                  <i class="bi bi-text-paragraph"></i> {{ book.series }}
                </span>
                <span class="text-warning d-flex align-items-center gap-1 fw-medium ms-auto">
                  <i class="bi bi-star-fill text-dark" style="font-size: 0.75rem;"></i> {{ book.status }}
                </span>
              </div>

              <div class="d-flex flex-column">
                <span class="fw-bold text-dark fs-5">{{ book.price }}</span>
              </div>
            </div>

          </div>
        </div>
      </div>

    </div>
  </div>
</template>

<style scoped>

.vanilla-bg-wrapper {
  min-height: 100vh;
  width: 100%;
  background-color: #fcf8f2; /* Теплый кремовый базовый цвет */
  background-image: 
    radial-gradient(at 10% 10%, rgba(24ff, 228, 225, 0.6) 0px, transparent 40%), /* Нежно-розовый */
    radial-gradient(at 90% 20%, rgba(255, 239, 213, 0.7) 0px, transparent 40%), /* Ванильный крем */
    radial-gradient(at 50% 80%, rgba(230, 240, 255, 0.5) 0px, transparent 50%); /* Мягкий лавандово-голубой */
  background-size: cover;
}


.book-card {
  background: rgba(255, 255, 255, 0.75) !important;
  backdrop-filter: blur(8px);
  border: 1px solid rgba(255, 255, 255, 0.4) !important;
  transition: transform 0.2s ease, box-shadow 0.2s ease;
}

.book-card:hover {
  transform: translateY(-4px);
  box-shadow: 0 8px 20px rgba(180, 160, 140, 0.15) !important;
}
</style>
