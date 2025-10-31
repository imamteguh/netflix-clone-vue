<template>
    <footer class="bg-black text-netflix-light-gray py-12 px-0">
        <div class="container mx-auto">
            <div class="flex space-x-4 mb-6">
                <a href="#" class="hover:text-white transition-colors">
                    <Icon icon="mdi:facebook" width="24"/>
                </a>
                <a href="#" class="hover:text-white transition-colors">
                    <Icon icon="mdi:instagram" width="24"/>
                </a>
                <a href="#" class="hover:text-white transition-colors">
                    <Icon icon="mdi:twitter" width="24"/>
                </a>
                <a href="#" class="hover:text-white transition-colors">
                    <Icon icon="mdi:youtube" width="24"/>
                </a>
            </div>
            <div class="grid grid-cols-2 md:grid-cols-4 gap-8 mb-8">
                <div v-for="(column, colIndex) in footerLinks" :key="colIndex" class="space-y-2">
                    <ul>
                        <li v-for="link in column" :key="link.name" class="mb-3">
                            <a :href="link.url" class="text-sm hover:underline">{{ link.name }}</a>
                        </li>
                    </ul>
                </div>
            </div>
            <button class="border border-netflix-light-gray px-4 py-2 text-sm mb-6 hover:text-white transition-colors">Service Code</button>
            <p class="text-xs">2025 Netflix Clone. This is a demo project for educational purpose only.</p>
        </div>
    </footer>
</template>
<script setup>
const footerLinks = [
    [
        { name: 'Audio and Subtitles', url: '#' },
        { name: 'Media Center', url: '#' },
        { name: 'Privacy', url: '#' },
        { name: 'Contact Us', url: '#' }
    ],
    [
        { name: 'Audio Description', url: '#' },
        { name: 'Investor Relations', url: '#' },
        { name: 'Legal Notices', url: '#' }
    ],
    [
        { name: 'Help Center', url: '#' },
        { name: 'Jobs', url: '#' },
        { name: 'Cookie Preferences', url: '#' }
    ],
    [
        { name: 'Gift Cards', url: '#' },
        { name: 'Terms of Use', url: '#' },
        { name: 'Corporate Information', url: '#' }
    ]
]
</script>