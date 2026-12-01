<script setup lang="ts">
/** Full-screen split frame for sign-in and registration: pitch left, form right. */
defineProps<{ title: string }>()
</script>

<template>
  <div class="auth">
    <aside class="intro">
      <div class="intro-body">
        <p class="pitch">Your medical history, in your pocket, readable only by you.</p>
        <ul>
          <li>Keep KTP and BPJS cards, lab results and scan videos together.</li>
          <li>Open them at any clinic, on your phone.</li>
          <li>Share a record only when you approve, with a key only you can give.</li>
        </ul>
      </div>
      <p class="foot">Your password is never stored: it is the key to your records.</p>
    </aside>
    <section class="form-side">
      <div class="form-col">
        <p class="brand">Cipher Safe</p>
        <h1>{{ title }}</h1>
        <slot />
      </div>
    </section>
  </div>
</template>

<style scoped>
.auth {
  min-height: 100vh;
  display: grid;
  grid-template-columns: minmax(0, 1.15fr) minmax(0, 1fr);
}

.intro {
  display: flex;
  flex-direction: column;
  justify-content: center;
  padding: 3rem clamp(2rem, 6vw, 6rem);
  color: var(--accent-ink);
  background:
    radial-gradient(circle at 115% -10%, rgb(255 255 255 / 0.14) 0 30%, transparent 30.2%),
    radial-gradient(circle at 115% -10%, rgb(255 255 255 / 0.08) 0 45%, transparent 45.2%),
    linear-gradient(160deg, var(--accent), #08443f);
}

.intro-body {
  margin: auto 0;
}

.pitch {
  font-size: clamp(2rem, 3.6vw, 3rem);
  font-weight: 800;
  line-height: 1.1;
  letter-spacing: -0.02em;
  max-width: 15ch;
  margin: 0 0 1.75rem;
}

.intro ul {
  margin: 0;
  padding-left: 1.2rem;
  max-width: 38ch;
  display: grid;
  gap: 0.5rem;
  color: rgb(255 255 255 / 0.85);
}

.foot {
  margin: 2rem 0 0;
  font-size: 0.9rem;
  color: rgb(255 255 255 / 0.7);
}

.form-side {
  display: grid;
  place-items: center;
  padding: 3rem 1.5rem;
  background: var(--sheet);
}

.form-col {
  width: 100%;
  max-width: 380px;
}

.brand {
  font-weight: 800;
  font-size: 1.3rem;
  color: var(--accent);
  margin: 0 0 2.5rem;
}

.form-col h1 {
  font-size: 1.9rem;
  margin-bottom: 1.25rem;
}

@media (max-width: 780px) {
  .auth {
    grid-template-columns: 1fr;
  }

  .intro {
    padding: 2rem 1.25rem;
  }

  .pitch {
    font-size: 1.6rem;
    margin: 0;
  }

  .intro ul,
  .foot {
    display: none;
  }

  .form-side {
    padding: 2rem 1.25rem;
    place-items: start center;
  }

  .brand {
    display: none;
  }
}
</style>
