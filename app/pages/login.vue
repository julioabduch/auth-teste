<template>
  <div class="min-h-screen bg-gradient-to-br from-blue-500 via-purple-500 to-pink-500 flex items-center justify-center p-4">
    <LoginForm @submit="handleLogin" />
  </div>
</template>

<script setup lang="ts">
interface LoginData {
  email: string
  password: string
  rememberMe: boolean
}

const { login, user } = useAuth()
const router = useRouter()

// Se já estiver logado, redireciona para home
watch(user, () => {
  if (user.value) {
    navigateTo('/')
  }
}, { immediate: true })

const handleLogin = async (data: LoginData) => {
  try {
    await login(data.email, data.password)
    // Após login bem-sucedido, redireciona para home
    await navigateTo('/')
  } catch (error: any) {
    console.error('Erro ao fazer login:', error.message)
    // Aqui você pode adicionar notificação de erro para o usuário
    alert('Erro ao fazer login: ' + error.message)
  }
}
</script>
