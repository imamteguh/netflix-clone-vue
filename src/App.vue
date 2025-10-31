<template>
  <div class="min-h-screen bg-netflix-dark text-white font-sans overflow-x-hidden">
    <AppHeader />
    <HeroBanner :featured="featuredContent" />
    <div class="relative z-10 -mt-32 pb-20 space-y-16 max-w-screen overflow-x-hidden">
      <SpotlightCarousel :items="spotlightCarousel" data-aos="fade-up" />
      <MovieRow :title="movieRows[0].title" :movies="movieRows[0].movies" :size="movieRows[0].size" :type="movieRows[0].type" data-aos="fade-up" />
      <FeaturedCategory title="New & Popular" :featured="movieRows[1].movies[0]" :items="movieRows[1].movies.slice(1, 5)" data-aos="fade-up" />
      <GenreGrid title="Browse by Genre" :genres="genres" data-aos="fade-up" />
      <MovieRow :title="movieRows[2].title" :movies="movieRows[2].movies" :size="movieRows[2].size" :type="movieRows[2].type" data-aos="fade-up" />
    </div>
    <AppFooter />
  </div>
</template>

<script setup>
import { ref, onMounted } from 'vue';
import AOS from 'aos';
import 'aos/dist/aos.css';
import AppHeader from './components/AppHeader.vue';
import HeroBanner from './components/HeroBanner.vue';
import SpotlightCarousel from './components/SpotlightCarousel.vue';
import MovieRow from './components/MovieRow.vue';
import FeaturedCategory from './components/FeaturedCategory.vue';
import GenreGrid from './components/GenreGrid.vue';
import AppFooter from './components/AppFooter.vue';

const featuredContent = ref({
  title: 'Stranger Things',
  description: `When a young boy vanishes, a small town uncovers a mystery involving secret experiments,
   terrifying supernatural forces, and one strange little girl.`,
  imageUrl: 'https://i.pinimg.com/1200x/f2/8d/d0/f28dd0caa63545e744b335c8e9689f9b.jpg',
  genres: ['Sci-Fi', 'Drama', 'Horror'],
  year: 2016,
  seasons: 4,
  rating: 8.7
})

const spotlightCarousel = ref([
  {
    id: 1,
    title: 'Superman',
    description: 'A mutated monster-hunter for hire journeys toward his destiny in a turbulent world where people often prove more wicked than beasts.',
    imageUrl: 'https://i.pinimg.com/736x/4e/ac/c9/4eacc9f48bfb15b1ef9685ce690c1f6a.jpg'
  },
  {
    id: 2,
    title: 'Money Heist',
    description: 'An unusual group of robbers attempt to carry out the most perfect robbery in Spanish history - stealing 2.4 billion euros from the Royal Mint of Spain.',
    imageUrl: 'https://i.pinimg.com/736x/0a/e2/6c/0ae26caedfa2f916201378c6bf120d48.jpg'
  },
  {
    id: 3,
    title: 'Zootopie',
    description: 'Wealth, lust, and betrayal set in the backdrop of Regency-era England, seen through the eyes of the powerful Bridgerton family.',
    imageUrl: 'https://i.pinimg.com/1200x/93/0e/bd/930ebdcbe7dda50d57f4fa109ca7bb4c.jpg'
  },
  {
    id: 4,
    title: 'Spiderman: No Way Home',
    description: 'Follows the political rivalries and romance of Queen Elizabeth II\'s reign and the events that shaped the second half of the twentieth century.',
    imageUrl: 'https://i.pinimg.com/1200x/ef/cc/08/efcc089d885cfbb3d1f7eae282f1d453.jpg'
  },
  {
    id: 5,
    title: 'Ozark',
    description: 'A financial advisor drags his family from Chicago to the Missouri Ozarks, where he must launder money to appease a drug boss.',
    imageUrl: 'https://i.pinimg.com/1200x/a2/3b/e0/a23be0b6f8bc93891164c27b03b0fa68.jpg'
  }
]);

const genres = ref([
  { name: 'Action', imageUrl: 'https://i.pinimg.com/1200x/43/14/95/431495b24c12c9f2befa91c7efdc2b73.jpg' },
  { name: 'Drama', imageUrl: 'https://i.pinimg.com/1200x/75/bc/e4/75bce4f21d3a2293a23940b8433000e2.jpg' },
  { name: 'Comedy', imageUrl: 'https://i.pinimg.com/736x/9b/98/4b/9b984b6bc302fb3ffc68c1ce0495e81d.jpg' },
  { name: 'Horror', imageUrl: 'https://i.pinimg.com/1200x/43/14/95/431495b24c12c9f2befa91c7efdc2b73.jpg' },
  { name: 'Sci-Fi', imageUrl: 'https://i.pinimg.com/1200x/74/c6/72/74c672e7b847f84cc067b789b6fe91c6.jpg' },
  { name: 'Romance', imageUrl: 'https://i.pinimg.com/736x/a5/cc/ab/a5ccabe925722d2e3340f483c39d675e.jpg' },
])

const movieRows = ref([
  {
    title: 'Contunue Watching',
    movies: [
      {
        id: 1,
        title: 'Avatar: The Way of Water',
        imageUrl: 'https://i.pinimg.com/1200x/67/4e/b6/674eb674005d93f4d683cee78b7751ce.jpg'
      },
      {
        id: 2,
        title: 'Titanic',
        imageUrl: 'https://i.pinimg.com/1200x/d1/0e/a7/d10ea7a49ea2bc59842ca422f4caf749.jpg'
      },
      {
        id: 3,
        title: 'Twilight',
        imageUrl: 'https://i.pinimg.com/736x/33/f7/9b/33f79b132839ab1d3ec0796949d41839.jpg'
      },
      {
        id: 4,
        title: 'Civil War',
        imageUrl: 'https://i.pinimg.com/1200x/b6/5c/87/b65c87ba055bb5e582ac5023e2c60e96.jpg'
      },
      {
        id: 5,
        title: 'Superman',
        imageUrl: 'https://i.pinimg.com/736x/4e/ac/c9/4eacc9f48bfb15b1ef9685ce690c1f6a.jpg'
      },
      {
        id: 6,
        title: 'Doctor Strange',
        imageUrl: 'https://i.pinimg.com/1200x/9a/3a/ef/9a3aef06a242109abbf6f441c173bf21.jpg'
      }
    ],
    size: 'medium',
    type: 'progress'
  },
  {
    title: 'Popular on Netflix',
    movies: [
      {
        id: 7,
        title: 'Avatar',
        imageUrl: 'https://i.pinimg.com/1200x/67/4e/b6/674eb674005d93f4d683cee78b7751ce.jpg',
        rating: 8.8,
        year: 2009,
        duration: '2h 42m',
        description: `In the 22nd century, a paraplegic Marine dispatched to the moon Pandora on a unique mission becomes torn between following his orders and protecting the world he feels is his home.`,
      },
      {
        id: 8,
        title: 'Titanic',
        imageUrl: 'https://i.pinimg.com/1200x/d1/0e/a7/d10ea7a49ea2bc59842ca422f4caf749.jpg',
        rating: 8.8,
        year: 2009,
        duration: '2h 42m',
        description: `In the 22nd century, a paraplegic Marine dispatched to the moon Pandora on a unique mission becomes torn between following his orders and protecting the world he feels is his home.`,
      },
      {
        id: 9,
        title: 'Twilight',
        imageUrl: 'https://i.pinimg.com/736x/33/f7/9b/33f79b132839ab1d3ec0796949d41839.jpg',
        rating: 8.8,
        year: 2009,
        duration: '2h 42m',
        description: `In the 22nd century, a paraplegic Marine dispatched to the moon Pandora on a unique mission becomes torn between following his orders and protecting the world he feels is his home.`,
      },
      {
        id: 10,
        title: 'Civil War',
        imageUrl: 'https://i.pinimg.com/1200x/b6/5c/87/b65c87ba055bb5e582ac5023e2c60e96.jpg',
        rating: 8.8,
        year: 2009,
        duration: '2h 42m',
        description: `In the 22nd century, a paraplegic Marine dispatched to the moon Pandora on a unique mission becomes torn between following his orders and protecting the world he feels is his home.`,
      },
      {
        id: 11,
        title: 'Superman',
        imageUrl: 'https://i.pinimg.com/736x/4e/ac/c9/4eacc9f48bfb15b1ef9685ce690c1f6a.jpg',
        rating: 8.8,
        year: 2009,
        duration: '2h 42m',
        description: `In the 22nd century, a paraplegic Marine dispatched to the moon Pandora on a unique mission becomes torn between following his orders and protecting the world he feels is his home.`,
      },
    ],
    size: 'large',
    type: 'rating'
  },
  {
    title: 'Trending Now',
    movies: [
      {
        id: 13,
        title: 'Jumanji',
        imageUrl: 'https://i.pinimg.com/1200x/ae/be/de/aebedea565116005359ffa4b29344622.jpg'
      },
      {
        id: 14,
        title: 'Ratatouille',
        imageUrl: 'https://i.pinimg.com/1200x/ad/13/20/ad13206fb7b7b05541b3bc2a7281fd2f.jpg'
      },
      {
        id: 15,
        title: 'Dora',
        imageUrl: 'https://i.pinimg.com/1200x/31/12/1d/31121d2058a5aa4da918d4eca3aec39f.jpg'
      },
      {
        id: 16,
        title: 'Civil War',
        imageUrl: 'https://i.pinimg.com/1200x/b6/5c/87/b65c87ba055bb5e582ac5023e2c60e96.jpg'
      },
      {
        id: 17,
        title: 'Superman',
        imageUrl: 'https://i.pinimg.com/736x/4e/ac/c9/4eacc9f48bfb15b1ef9685ce690c1f6a.jpg'
      },
      {
        id: 18,
        title: 'Doctor Strange',
        imageUrl: 'https://i.pinimg.com/1200x/9a/3a/ef/9a3aef06a242109abbf6f441c173bf21.jpg'
      }
    ],
    size: 'medium',
    type: 'tranding'
  },
])

onMounted(() => {
  AOS.init({
    duration: 800,
    easing: 'ease-in-out',
    once: true,
    offset: 100,
  });
})
</script>