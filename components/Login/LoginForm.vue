<template>
  <div class="login-page">
    <transition name="toast">
      <div v-if="alert.showAlert" class="login-toast" :class="'toast-' + alert.variant">
        <div class="toast-icon">
          <font-awesome-icon v-if="alert.variant == 'success'" icon="circle-check" />
          <font-awesome-icon v-else-if="alert.variant == 'danger'" icon="circle-exclamation" />
          <font-awesome-icon v-else icon="info-circle" />
        </div>
        <span class="toast-msg">{{ alert.message }}</span>
        <button class="toast-close" @click="alert.showAlert = 0">&times;</button>
      </div>
    </transition>

    <div class="login-shell">
      <section class="brand-panel">
        <div class="brand-overlay"></div>
        <div class="brand-content">
          <img class="brand-logo" src="/city_logo.png" alt="City of Koronadal logo" />
          <p class="brand-eyebrow">City Government of Koronadal</p>
          <div class="brand-system-mark"><font-awesome-icon icon="boxes-stacked" /> AIMS · Asset Registry</div>
          <h1 class="brand-title">Asset Management<br />System</h1>
          <p class="brand-copy">A central workspace for government property, inventory, asset assignments, and accountability.</p>
          <div class="brand-features"><span><font-awesome-icon icon="check-circle" /> Asset records</span><span><font-awesome-icon icon="check-circle" /> Inventory tracking</span><span><font-awesome-icon icon="check-circle" /> Property accountability</span></div>
        </div>
      </section>

      <section class="form-panel">
        <div class="form-card">
          <div class="form-header">
            <p class="form-eyebrow">Authorized personnel only</p>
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
              <button class="eye-btn" @click="show()" type="button" tabindex="-1" aria-label="Toggle password visibility">
                <font-awesome-icon :icon="icn" />
              </button>
            </div>

            <button class="login-btn" type="button" :disabled="isLoggingIn" @click="login()">
              <span>{{ isLoggingIn ? "Signing in..." : "Sign in to AIMS" }}</span>
              <font-awesome-icon icon="arrow-right" class="btn-arrow" />
            </button>

            <p class="login-hint"><font-awesome-icon icon="lock" class="hint-icon" /> Secure access for authorized City Government personnel.</p>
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
  top: 24px;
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
@keyframes toastIn { from { opacity: 0; transform: translateY(-10px); } to { opacity: 1; transform: translateY(0); } }
@keyframes toastOut { from { opacity: 1; transform: translateY(0); } to { opacity: 0; transform: translateY(-10px); } }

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
  .login-toast { left: 14px; right: 14px; min-width: 0; max-width: none; }
}
</style>
