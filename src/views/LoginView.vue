<script setup>
import { ref } from 'vue';
import { useAuth } from '@/composables/useAuth';
import { useRoute, useRouter } from 'vue-router';

const { login } = useAuth();
const route = useRoute();
const router = useRouter();

const email = ref('');
const password = ref('');

const handleLogin = async () => {
  try {
    await login(email.value, password.value);

    const redirectTo = route.query.redirect || { name: 'home' };
    
    console.log('Login successful', redirectTo);
    router.push(redirectTo);
  } catch (error) {
    console.error('Login failed:', error);
  }
};

</script>
<template>
    <section class="login-view">
        <h1>Login</h1>
        <form @submit.prevent="handleLogin">
            <div>
                <label for="email">Email:</label>
                <input type="email" id="email" v-model="email" required />
            </div>
            <div>
                <label for="password">Password:</label>
                <input type="password" id="password" v-model="password" required />
            </div>
            <button type="submit">Login</button>
        </form>
    </section>
</template>