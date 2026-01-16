<template>
  <div class="w-full max-w-md">
    <div class="bg-white rounded-2xl shadow-2xl p-8">
      <div class="text-center mb-8">
        <h2 class="text-3xl font-bold text-gray-800 mb-2">
          Bem-vindo de volta
        </h2>
        <p class="text-gray-600">
          Entre com sua conta para continuar
        </p>
      </div>

      <form @submit.prevent="handleSubmit" class="space-y-6">
        <BaseInput
          v-model="email"
          type="email"
          label="E-mail"
          placeholder="seu@email.com"
          required
          :error="errors.email"
        />

        <InputPassword
          v-model="password"
          label="Senha"
          placeholder="••••••••"
          required
          :error="errors.password"
        />

        <div class="flex items-center justify-between">
          <label class="flex items-center">
            <input
              v-model="rememberMe"
              type="checkbox"
              class="w-4 h-4 text-blue-600 border-gray-300 rounded focus:ring-blue-500"
            />
            <span class="ml-2 text-sm text-gray-600">Lembrar-me</span>
          </label>
          <a href="#" class="text-sm text-blue-600 hover:text-blue-700 font-medium">
            Esqueceu a senha?
          </a>
        </div>

        <BaseButton
          type="submit"
          variant="primary"
          :full-width="true"
          :loading="isLoading"
          loading-text="Entrando..."
        >
          Entrar
        </BaseButton>

        <div class="text-center mt-6">
          <p class="text-sm text-gray-600">
            Não tem uma conta?
            <a href="#" class="text-blue-600 hover:text-blue-700 font-medium">
              Cadastre-se
            </a>
          </p>
        </div>
      </form>
    </div>
  </div>
</template>

<script setup lang="ts">
const email = ref('')
const password = ref('')
const rememberMe = ref(false)
const isLoading = ref(false)
const errors = ref({
  email: '',
  password: ''
})

const emit = defineEmits<{
  submit: [data: { email: string; password: string; rememberMe: boolean }]
}>()

const handleSubmit = () => {
  // Limpar erros anteriores
  errors.value = {
    email: '',
    password: ''
  }

  // Validação básica
  let hasError = false

  if (!email.value) {
    errors.value.email = 'E-mail é obrigatório'
    hasError = true
  } else if (!/^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(email.value)) {
    errors.value.email = 'E-mail inválido'
    hasError = true
  }

  if (!password.value) {
    errors.value.password = 'Senha é obrigatória'
    hasError = true
  } else if (password.value.length < 6) {
    errors.value.password = 'Senha deve ter no mínimo 6 caracteres'
    hasError = true
  }

  if (hasError) return

  // Emitir evento de submit
  emit('submit', {
    email: email.value,
    password: password.value,
    rememberMe: rememberMe.value
  })
}
</script>
