<template>
  <div class="login-page">
    <transition name="toast">
      <div v-if="alert.showAlert" class="login-toast" role="status" :class="'toast-' + alert.variant">
        <div class="toast-icon">
          <font-awesome-icon v-if="alert.variant == 'success'" icon="circle-check" />
          <font-awesome-icon v-else-if="alert.variant == 'danger'" icon="circle-exclamation" />
          <font-awesome-icon v-else icon="info-circle" />
        </div>
        <span class="toast-msg">{{ alert.message }}</span>
        <button class="toast-close" aria-label="Dismiss notification" @click="alert.showAlert = 0">&times;</button>
      </div>
    </transition>

    <div class="login-shell">
      <section class="brand-panel">
        <div class="brand-content">
          <div class="asset-orbit" aria-hidden="true">
            <div class="orbit orbit-outer"></div><div class="orbit orbit-middle"></div><div class="orbit orbit-inner"></div>
            <div class="asset-device">
              <img src="/city_logo.png" alt="" />
              <strong>AIMS</strong><small>Asset Management</small>
              <div class="device-row"><font-awesome-icon icon="boxes-stacked" /> Asset records</div>
              <div class="device-row"><font-awesome-icon icon="check-circle" /> Inventory</div>
              <div class="device-row"><font-awesome-icon icon="check-circle" /> Accountability</div>
              <div class="device-bar"></div>
            </div>
          </div>
          <h1 class="brand-title">Asset Management System</h1>
          <p class="brand-eyebrow">City Government of Koronadal</p>
        </div>
      </section>

      <section class="form-panel">
        <div class="form-card">
          <div class="form-header">
            <img class="form-logo" src="/city_logo.png" alt="City of Koronadal" />
            <p class="form-eyebrow">Asset Management System</p>
            <h2 class="form-title">Welcome back</h2>
            <p class="form-subtitle">Sign in to manage your asset records.</p>
          </div>

          <div class="form-body">
            <label class="field-label" for="username">Username</label>
            <div class="input-group-custom">
              <font-awesome-icon icon="user" class="input-icon" />
              <input
                type="text"
                class="login-input"
                placeholder="Enter your username"
                v-model="user.username"
                @keyup.enter="login()"
                autocomplete="username"
                name="username"
                id="username"
              />
            </div>

            <label class="field-label" for="password">Password</label>
            <div class="input-group-custom">
              <font-awesome-icon icon="lock" class="input-icon" />
              <input
                :type="inpType"
                class="login-input"
                placeholder="Enter your password"
                v-model="user.pass"
                @keyup.enter="login()"
                autocomplete="current-password"
                name="password"
                id="password"
              />
              <button class="eye-btn" @click="show()" type="button" aria-label="Toggle password visibility">
                <font-awesome-icon :icon="icn" />
              </button>
            </div>

            <button class="login-btn" type="button" :disabled="isLoggingIn" @click="login()">
              <span>{{ isLoggingIn ? "Signing in..." : "Sign in" }}</span>
              <font-awesome-icon icon="arrow-right" class="btn-arrow" />
            </button>

            
          </div>

          <div class="login-footer">
            <p class="copyright">&copy;{{ year }} City Government of Koronadal</p>
          </div>
        </div>
      </section>
    </div>
  </div>
</template>

<script>
import axios from "axios";
export default {
  data() {
    return {
      pass: false,
      isLoggingIn: false,
      icn: "eye-slash",
      inpType: "password",
      user: {
        username: "",
        pass: "",
      },
      alert: {
        showAlert: false,
        variant: "",
        message: "",
        timer: null,
      },
    };
  },

  created() {
    localStorage.clear();
  },

  computed: {
    year() {
      return new Date().getFullYear();
    },
  },

  methods: {
    showAlert(message, variant) {
      if (this.alert.timer) clearTimeout(this.alert.timer);
      this.alert = { showAlert: true, variant, message, timer: null };
      this.alert.timer = setTimeout(() => {
        this.alert.showAlert = false;
      }, 3500);
    },

    async login() {
      if (this.isLoggingIn) return;
      if (!this.user.username.trim() || !this.user.pass) {
        this.showAlert("Enter your username and password.", "warning");
        return;
      }
      this.isLoggingIn = true;
      try {
        const res = await axios({
          method: "PUT",
          url: `${this.$axios.defaults.baseURL}/admin/user-accounts/login`,
          data: {
            user_name: this.user.username,
            password: this.user.pass,
          },
          headers: {
            "Content-Type": "application/json",
          },
        });

        if (res.data) {
          localStorage.setItem("token", res.data.token || "");
          localStorage.setItem(
            "user",
            res.data.firstName
              ? res.data.firstName + " " + (res.data.lastName || "")
              : ""
          );
          localStorage.setItem(
            "accessRights",
            JSON.stringify(res.data.modules || [])
          );
          localStorage.setItem("id", res.data.id || "");
          localStorage.setItem("role", res.data.role);

          if (res.data.isToReset == true) {
            this.$router.push(`/First_Login`);
            return;
          }

          this.showAlert(
            "Login successful! Redirecting...",
            "success"
          );

          setTimeout(() => {
            this.$router.push("/assets");
          }, 1000);
        }
      } catch (error) {
        if (error.response && error.response.status === 401) {
          this.showAlert(
            "The username and / or password is incorrect",
            "danger"
          );
        } else if (error.response) {
          this.showAlert(
            "Server error. Please try again later.",
            "danger"
          );
        } else if (error.request) {
          this.showAlert(
            "Cannot connect to server. Check your network.",
            "danger"
          );
        } else {
          this.showAlert(
            "An unexpected error occurred. Please try again.",
            "danger"
          );
        }
        console.error("Login error:", error);
      } finally {
        this.isLoggingIn = false;
      }
    },

    show() {
      this.pass = !this.pass;
      this.icn = this.pass ? "eye" : "eye-slash";
      this.inpType = this.pass ? "text" : "password";
    },
  },
};
</script>

<style scoped lang="scss">
$navy: #0b345f;
$navy-deep: #08243f;
$navy-light: #1a5276;
$accent: #f4c542;
$text: #1f2937;
$muted: #6b7280;
$border: #dbe3ea;
$bg: #f3f6f9;
$danger: #dc2626;
$success: #059669;

.login-page {
  min-height: 100vh;
  display: flex;
  align-items: center;
  justify-content: center;
  padding: 24px;
  background:
    radial-gradient(circle at top left, rgba(244, 197, 66, 0.12), transparent 28%),
    linear-gradient(135deg, #eef3f8 0%, #dfe8f1 100%);
  font-family: font_R, sans-serif;
}

.login-shell {
  width: min(1100px, 100%);
  min-height: 630px;
  display: grid;
  grid-template-columns: 1.07fr 0.93fr;
  background: #fff;
  border-radius: 20px;
  overflow: hidden;
  box-shadow: 0 24px 60px rgba(11, 52, 95, 0.18);
}

.brand-panel {
  position: relative;
  padding: 48px;
  display: flex;
  align-items: center;
  background: url("/cityhall.jpeg") center/cover no-repeat;
  color: #fff;
}

.brand-overlay {
  position: absolute;
  inset: 0;
  background: linear-gradient(155deg, rgba(5, 29, 59, 0.95) 0%, rgba(10, 52, 95, 0.86) 58%, rgba(8, 36, 63, 0.92) 100%);
}

.brand-content {
  position: relative;
  z-index: 1;
  max-width: 440px;
  text-align: left;
}

.brand-logo {
  width: 76px;
  height: auto;
  margin-bottom: 24px;
  filter: drop-shadow(0 6px 14px rgba(0, 0, 0, 0.25));
}

.brand-eyebrow, .form-eyebrow {
  margin: 0 0 10px;
  font-size: 12px;
  font-weight: 700;
  letter-spacing: 1.4px;
  text-transform: uppercase;
}

.brand-eyebrow { color: rgba(255, 255, 255, 0.72); }
.form-eyebrow { color: $navy-light; }

.brand-title {
  margin: 0 0 16px;
  font-family: font_B, sans-serif;
  font-size: clamp(30px, 4vw, 44px);
  line-height: 1.15;
  letter-spacing: -0.5px;
}

.brand-copy {
  margin: 0 0 28px;
  max-width: 380px;
  font-size: 15px;
  line-height: 1.7;
  color: rgba(255, 255, 255, 0.84);
}

.brand-meta {
  display: flex;
  flex-wrap: wrap;
  gap: 12px;
}

.meta-item {
  display: inline-flex;
  align-items: center;
  gap: 8px;
  padding: 10px 14px;
  border-radius: 999px;
  background: rgba(255, 255, 255, 0.1);
  border: 1px solid rgba(255, 255, 255, 0.14);
  font-size: 13px;
  color: rgba(255, 255, 255, 0.92);
}

.meta-icon { color: $accent; font-size: 13px; }

.form-panel {
  display: flex;
  align-items: center;
  justify-content: center;
  padding: 40px 24px;
  background: #fff;
}

.form-card {
  width: min(400px, 100%);
}

.form-header {
  margin-bottom: 28px;
}

.form-title {
  margin: 0 0 8px;
  font-family: font_B, sans-serif;
  font-size: 32px;
  color: $navy-deep;
  letter-spacing: -0.4px;
}

.form-subtitle {
  margin: 0;
  font-size: 14px;
  color: $muted;
  line-height: 1.5;
}

.form-body {
  display: flex;
  flex-direction: column;
}

.field-label {
  margin: 0 0 8px;
  font-size: 13px;
  font-weight: 600;
  color: #374151;
}

.input-group-custom {
  position: relative;
  display: flex;
  align-items: center;
  margin-bottom: 18px;
  background: #fbfdff;
  border: 1px solid $border;
  border-radius: 12px;
  transition: border-color 0.2s ease, box-shadow 0.2s ease, background 0.2s ease;

  &:focus-within {
    background: #fff;
    border-color: rgba(11, 52, 95, 0.45);
    box-shadow: 0 0 0 4px rgba(11, 52, 95, 0.1);
  }
}

.input-icon {
  flex-shrink: 0;
  margin-left: 14px;
  color: #7b8794;
  font-size: 14px;
  transition: color 0.2s ease;
}

.input-group-custom:focus-within .input-icon { color: $navy; }

.login-input {
  flex: 1;
  width: 100%;
  min-width: 0;
  padding: 14px 12px;
  border: none;
  outline: none;
  background: transparent;
  color: $text;
  font-size: 14px;
  font-family: font_P, sans-serif;

  &::placeholder { color: #94a3b8; }

  &:-webkit-autofill {
    -webkit-box-shadow: 0 0 0 100px #fbfdff inset;
    -webkit-text-fill-color: $text;
  }
}

.eye-btn {
  width: 40px;
  height: 40px;
  margin-right: 4px;
  display: inline-flex;
  align-items: center;
  justify-content: center;
  border: none;
  border-radius: 10px;
  background: transparent;
  color: #7b8794;
  cursor: pointer;
  transition: background 0.2s ease, color 0.2s ease;

  &:hover { background: rgba(11, 52, 95, 0.06); color: $navy; }
  &:focus-visible { outline: 2px solid rgba(11, 52, 95, 0.35); outline-offset: 2px; }
}

.login-btn {
  width: 100%;
  margin-top: 4px;
  padding: 14px 20px;
  display: inline-flex;
  align-items: center;
  justify-content: center;
  gap: 10px;
  border: none;
  border-radius: 12px;
  background: linear-gradient(135deg, $navy 0%, $navy-light 100%);
  color: #fff;
  font-size: 15px;
  font-weight: 700;
  font-family: font_M, sans-serif;
  cursor: pointer;
  transition: transform 0.2s ease, box-shadow 0.2s ease, filter 0.2s ease;

  &:hover {
    transform: translateY(-1px);
    box-shadow: 0 10px 24px rgba(11, 52, 95, 0.28);
    filter: saturate(1.03);
  }
  &:active { transform: translateY(0); }
  &:disabled { opacity: .7; cursor: wait; transform: none; }
  .btn-arrow { font-size: 13px; transition: transform 0.2s ease; }
  &:hover .btn-arrow { transform: translateX(3px); }
}

.login-hint {
  margin: 18px 0 0;
  padding: 12px 14px;
  border-radius: 10px;
  background: #f8fafc;
  border: 1px solid #edf2f7;
  font-size: 12px;
  color: $muted;
  text-align: center;

  .hint-icon { margin-right: 6px; color: $navy-light; }
  strong { color: $navy-deep; font-family: font_M, sans-serif; }
}

.login-footer {
  margin-top: 28px;
  padding-top: 18px;
  border-top: 1px solid #edf2f7;
  text-align: center;
}

.copyright {
  margin: 0;
  font-size: 12px;
  color: #94a3b8;
}

.login-toast {
  position: fixed;
  bottom: 24px;
  right: 24px;
  z-index: 10000;
  display: flex;
  align-items: center;
  gap: 10px;
  min-width: 320px;
  max-width: 440px;
  padding: 14px 16px;
  border-radius: 12px;
  color: #fff;
  font-size: 14px;
  box-shadow: 0 12px 30px rgba(0, 0, 0, 0.18);
  background: linear-gradient(135deg, #1559a6, #2479ce);
  &.toast-success { background: linear-gradient(135deg, $success, #10b981); }
  &.toast-danger { background: linear-gradient(135deg, $danger, #ef4444); }
  &.toast-warning { background: linear-gradient(135deg, #d97706, #f59e0b); }
}
.toast-icon { width: 20px; display: flex; justify-content: center; }
.toast-msg { flex: 1; line-height: 1.4; }
.toast-close {
  width: 28px; height: 28px; border: none; border-radius: 50%;
  background: rgba(255,255,255,0.16); color: #fff; font-size: 18px; cursor: pointer;
  &:hover { background: rgba(255,255,255,0.26); }
}

.toast-enter-active { animation: toastIn 0.3s ease-out; }
.toast-leave-active { animation: toastOut 0.25s ease-in forwards; }
@keyframes toastIn { from { opacity: 0; transform: translateY(10px); } to { opacity: 1; transform: translateY(0); } }
@keyframes toastOut { from { opacity: 1; transform: translateY(0); } to { opacity: 0; transform: translateY(10px); } }

.brand-system-mark { display: inline-flex; align-items: center; gap: 10px; padding: 9px 13px; margin: 4px 0 22px; border: 1px solid rgba(255,255,255,.24); border-radius: 8px; background: rgba(255,255,255,.10); color: #fff; font-size: 12px; font-weight: 700; letter-spacing: .04em; }
.brand-features { display: flex; flex-wrap: wrap; gap: 10px 18px; margin-top: 28px; font-size: 12px; color: #eef5ff; }
.brand-features span { display: inline-flex; align-items: center; gap: 7px; }
.brand-features svg { color: #f4c542; }
.login-page .field-label { display: block; text-align: left; }
.login-page button { color: inherit; }
.login-page .login-btn, .login-page .login-toast button { color: #fff; }
.login-page .login-input { padding: 14px 12px !important; }
@media (max-width: 900px) {
  .login-shell { grid-template-columns: 1fr; min-height: auto; }
  .brand-panel { min-height: 280px; padding: 32px; align-items: flex-end; }
  .brand-copy { margin-bottom: 20px; }
  .form-panel { padding: 32px 24px 36px; }
}

@media (max-width: 520px) {
  .login-page { padding: 14px; }
  .login-shell { border-radius: 16px; }
  .brand-panel { min-height: 240px; padding: 24px; }
  .brand-logo { width: 60px; margin-bottom: 16px; }
  .brand-title { font-size: 30px; }
  .brand-meta { gap: 8px; }
  .meta-item { width: 100%; justify-content: center; }
  .form-panel { padding: 24px 18px 28px; }
  .form-title { font-size: 28px; }
  .login-toast { bottom: 14px; left: 14px; right: 14px; min-width: 0; max-width: none; }
}

/* Open, white split-screen layout inspired by the supplied reference. */
.login-page { background: #fff; padding: 32px; }
.login-shell { width: min(1200px, 100%); min-height: calc(100vh - 64px); grid-template-columns: 1.1fr 1fr; border-radius: 0; box-shadow: none; overflow: visible; }
.brand-panel { background: #fff; color: $navy; justify-content: center; align-items: center; padding: 24px; }
.brand-content { width: 100%; max-width: 510px; text-align: center; }
.brand-title { font-size: clamp(22px, 2.4vw, 32px); margin: 24px 0 8px; color: $navy; }
.brand-eyebrow { color: $muted; letter-spacing: .6px; text-transform: none; }
.asset-orbit { position: relative; width: min(100%, 390px); aspect-ratio: 1; margin: auto; display: grid; place-items: center; }
.orbit { position: absolute; border: 1.5px solid rgba(21,89,166,.38); border-radius: 50%; }
.orbit-outer { inset: 0; }
.orbit-middle { inset: 9%; }
.orbit-inner { inset: 18%; }
.orbit::after { content: ""; position: absolute; top: 8%; left: 20%; width: 12px; height: 12px; border: 3px solid white; background: #1559a6; border-radius: 50%; box-shadow: 0 0 0 1px #1559a6; }
.orbit-middle::after { top: 55%; left: 96%; background: $accent; }
.orbit-inner::after { top: 70%; left: 1%; }
.asset-device { position: relative; z-index: 1; width: 48%; min-width: 155px; aspect-ratio: 0.57; border: 6px solid $navy-deep; border-radius: 24px; background: #fff; box-shadow: 0 18px 35px rgba(11,52,95,.19); padding: 24px 10px 16px; display: flex; flex-direction: column; align-items: center; gap: 8px; }
.asset-device img { width: 42px; height: 42px; object-fit: contain; }
.asset-device strong { font-size: 22px; line-height: 1; }
.asset-device small { font-size: 10px; color: $muted; margin-bottom: 8px; }
.device-row { width: 100%; background: #f3f6f9; border: 1px solid $border; border-radius: 6px; padding: 9px 5px; font-size: 10px; text-align: left; white-space: nowrap; }
.device-row svg { margin-right: 4px; color: #1559a6; }
.device-bar { margin-top: auto; width: 42%; height: 4px; border-radius: 5px; background: $navy; }
.form-panel { padding: 40px; }
.form-card { width: min(360px, 100%); }
.form-header { text-align: center; margin-bottom: 34px; }
.form-logo { width: 64px; height: 64px; object-fit: contain; margin-bottom: 16px; }
.form-eyebrow { letter-spacing: .5px; font-size: 11px; }
.form-title { font-size: 32px; }
.input-group-custom { background: white; border-radius: 8px; margin-bottom: 22px; }
.login-btn { background: #0b345f; border-radius: 8px; margin-top: 18px; }
.login-footer { border: 0; margin-top: 24px; }
@media (max-width: 900px) {
  .login-shell { grid-template-columns: 1fr; min-height: calc(100vh - 64px); }
  .brand-panel { display: none; }
  .form-panel { padding: 24px 12px; }
}
@media (max-width: 520px) {
  .login-page { padding: 20px; }
  .login-shell { min-height: calc(100vh - 40px); }
  .form-panel { padding: 16px 0; }
}
</style>
