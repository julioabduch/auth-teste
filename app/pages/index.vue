<template>
  <div class="min-h-screen bg-gradient-to-br from-blue-500 to-purple-600 flex items-center justify-center p-4">
    <div class="max-w-2xl w-full">
      <div class="bg-white rounded-2xl shadow-2xl p-8 md:p-12">
        <div v-if="user" class="mb-4 flex justify-between items-center">
          <p class="text-sm text-gray-600">
            Logado como: <span class="font-semibold">{{ user.email }}</span>
          </p>
          <BaseButton @click="handleLogout" variant="danger">
            Sair
          </BaseButton>
        </div>
        
        <h1 class="text-4xl md:text-5xl font-bold text-gray-800 mb-4">
          Olá, Nuxt 4! 👋
        </h1>
        <p class="text-lg text-gray-600 mb-8">
          Esta é uma página de teste usando <span class="font-semibold text-blue-600">Tailwind CSS</span>
        </p>
        
        <div class="grid grid-cols-1 md:grid-cols-3 gap-4 mb-8">
          <div class="bg-blue-100 p-6 rounded-lg text-center hover:shadow-lg transition-shadow">
            <div class="text-3xl mb-2">🚀</div>
            <h3 class="font-semibold text-gray-800">Rápido</h3>
          </div>
          <div class="bg-purple-100 p-6 rounded-lg text-center hover:shadow-lg transition-shadow">
            <div class="text-3xl mb-2">⚡</div>
            <h3 class="font-semibold text-gray-800">Moderno</h3>
          </div>
          <div class="bg-pink-100 p-6 rounded-lg text-center hover:shadow-lg transition-shadow">
            <div class="text-3xl mb-2">✨</div>
            <h3 class="font-semibold text-gray-800">Elegante</h3>
          </div>
        </div>

        <button class="w-full bg-gradient-to-r from-blue-500 to-purple-600 text-white font-semibold py-3 px-6 rounded-lg hover:from-blue-600 hover:to-purple-700 transition-all transform hover:scale-105 shadow-lg">
          Clique para testar
        </button>
      </div>
    </div>
  </div>
</template>

<script setup lang="ts">
const { user, logout } = useAuth()

const handleLogout = async () => {
  try {
    await logout()
  } catch (error: any) {
    console.error('Erro ao fazer logout:', error.message)
    alert('Erro ao fazer logout: ' + error.message)
  }
}
</script>
