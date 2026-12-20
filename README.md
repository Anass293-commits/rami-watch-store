<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>مقسّم الراتب الذكي</title>
  <script src="https://cdn.tailwindcss.com"></script>
  <link href="https://fonts.googleapis.com/css2?family=Tajawal:wght@400;500;700;800&display=swap" rel="stylesheet">
  <style>
    body { font-family: 'Tajawal', sans-serif; background-color: #090d16; color: #f1f5f9; }
    .card { background: #111827; border: 1px solid #1f2937; border-radius: 1rem; }
    .input-box { background: #0b1120; border: 1px solid #374151; color: #f9fafb; border-radius: 0.75rem; padding: 0.65rem 0.9rem; width: 100%; outline: none; transition: border-color 0.2s; }
    .input-box:focus { border-color: #3b82f6; }
    .btn-primary { background: #2563eb; color: white; font-weight: 700; border-radius: 0.75rem; padding: 0.7rem 1.2rem; transition: background 0.2s; cursor: pointer; }
    .btn-primary:hover { background: #1d4ed8; }
    .hidden { display: none !important; }
    input[type="email"], input[type="tel"], input[type="date"], input[type="password"] { direction: ltr; text-align: left; }
  </style>
</head>
<body class="min-h-screen p-4 md:p-6">

  <!-- شاشة تسجيل الدخول / إنشاء الحساب -->
  <div id="authScreen" class="max-w-md mx-auto mt-10 card p-6 shadow-2xl">
    <div class="text-center mb-6">
      <h1 class="text-2xl font-extrabold text-blue-400">مقسّم الراتب الذكي</h1>
      <p class="text-slate-400 text-sm mt-1">قسم راتبك على أيام العمل والعطل وادّخر بسهولة</p>
    </div>

    <div class="flex gap-2 mb-5 bg-slate-900 p-1 rounded-xl">
      <button id="tabLogin" onclick="switchAuthTab('login')" class="flex-1 py-2 rounded-lg text-sm font-bold bg-blue-600 text-white">تسجيل الدخول</button>
      <button id="tabRegister" onclick="switchAuthTab('register')" class="flex-1 py-2 rounded-lg text-sm font-bold text-slate-400">حساب جديد</button>
    </div>

    <div id="authError" class="hidden bg-red-900/40 border border-red-500 text-red-200 text-sm p-3 rounded-lg mb-4"></div>

    <!-- نموذج الدخول -->
    <form id="loginForm" onsubmit="handleLogin(event)" class="space-y-4">
      <div>
        <label class="block text-sm text-slate-300 mb-1">البريد الإلكتروني</label>
        <input id="loginEmail" type="email" inputmode="email" autocapitalize="none" spellcheck="false" autocomplete="email" class="input-box" placeholder="name@example.com" required />
      </div>
      <div>
        <label class="block text-sm text-slate-300 mb-1">كلمة المرور</label>
        <input id="loginPassword" type="password" class="input-box" placeholder="••••••••" required />
      </div>
      <button type="submit" class="btn-primary w-full">دخول</button>
    </form>

    <!-- نموذج إنشاء حساب -->
    <form id="registerForm" onsubmit="handleRegister(event)" class="space-y-3 hidden">
      <div>
        <label class="block text-sm text-slate-300 mb-1">الاسم الكامل</label>
        <input id="regName" type="text" class="input-box" placeholder="أدخل اسمك" required />
      </div>
      <div>
        <label class="block text-sm text-slate-300 mb-1">تاريخ الميلاد</label>
        <input id="regBirth" type="date" class="input-box" required />
      </div>
      <div>
        <label class="block text-sm text-slate-300 mb-1">رقم الهاتف</label>
        <input id="regPhone" type="tel" class="input-box" placeholder="+212600000000" required />
      </div>
      <div>
        <label class="block text-sm text-slate-300 mb-1">البريد الإلكتروني</label>
        <input id="regEmail" type="email" inputmode="email" autocapitalize="none" spellcheck="false" autocomplete="email" class="input-box" placeholder="name@example.com" required />
      </div>
      <div>
        <label class="block text-sm text-slate-300 mb-1">كلمة المرور</label>
        <input id="regPassword" type="password" minlength="6" class="input-box" placeholder="6 أحرف على الأقل" required />
      </div>
      <button type="submit" class="btn-primary w-full mt-2">إنشاء الحساب</button>
    </form>
  </div>

  <!-- التطبيق الرئيسي -->
  <div id="appScreen" class="max-w-4xl mx-auto hidden space-y-5">
    <!-- الشريط العلوي -->
    <header class="card p-4 flex flex-wrap justify-between items-center gap-3">
      <div>
        <h2 class="text-xl font-bold text-blue-400">مقسّم الراتب الذكي</h2>
        <p class="text-xs text-slate-400">مرحباً، <span id="userNameDisplay" class="text-slate-200 font-bold"></span></p>
      </div>
      <div class="flex gap-2">
        <button onclick="showSection('dashboard')" class="px-3 py-1.5 rounded-lg bg-slate-800 hover:bg-slate-700 text-sm">الرئيسية</button>
        <button onclick="showSection('profile')" class="px-3 py-1.5 rounded-lg bg-slate-800 hover:bg-slate-700 text-sm">حسابي</button>
        <button onclick="logout()" class="px-3 py-1.5 rounded-lg bg-red-900/50 hover:bg-red-800 text-red-200 text-sm">خروج</button>
      </div>
    </header>

    <!-- لوحة التحكم -->
    <main id="dashboardSection" class="space-y-5">
      <div class="grid md:grid-cols-2 gap-4">
        <!-- إعدادات الراتب -->
        <div class="card p-5 space-y-4">
          <h3 class="font-bold text-lg text-slate-100">إعدادات الراتب والأيام</h3>
          <div class="grid grid-cols-2 gap-3">
            <div>
              <label class="text-xs text-slate-400">الراتب الشهري (DH)</label>
              <input id="salaryInput" type="number" min="0" value="4000" oninput="saveAndCalc()" class="input-box mt-1" />
            </div>
            <div>
              <label class="text-xs text-slate-400">نسبة الادخار (%)</label>
              <input id="savingPctInput" type="number" min="0" max="90" value="20" oninput="saveAndCalc()" class="input-box mt-1" />
            </div>
            <div>
              <label class="text-xs text-slate-400">أيام العمل</label>
              <input id="workDaysInput" type="number" min="0" max="31" value="22" oninput="saveAndCalc()" class="input-box mt-1" />
            </div>
            <div>
              <label class="text-xs text-slate-400">أيام العطل</label>
              <input id="offDaysInput" type="number" min="0" max="31" value="8" oninput="saveAndCalc()" class="input-box mt-1" />
            </div>
          </div>
          <div>
            <label class="text-xs text-slate-400">معامل إنفاق يوم العطلة: <span id="factorLabel" class="text-blue-400 font-bold">1.5x</span></label>
            <input id="offFactorInput" type="range" min="1" max="2.5" step="0.1" value="1.5" oninput="saveAndCalc()" class="w-full mt-1" />
          </div>
        </div>

        <!-- المصاريف الثابتة -->
        <div class="card p-5 space-y-3">
          <h3 class="font-bold text-lg text-slate-100">المصاريف الثابتة</h3>
          <div class="flex gap-2">
            <input id="expName" type="text" placeholder="مثال: كراء، إنترنت" class="input-box" />
            <input id="expAmount" type="number" min="0" placeholder="المبلغ" class="input-box w-28" />
            <button onclick="addExpense()" class="btn-primary px-4">+</button>
          </div>
          <ul id="expensesList" class="space-y-2 max-h-40 overflow-y-auto text-sm"></ul>
          <div class="text-xs text-slate-400 pt-2 border-t border-slate-800 flex justify-between">
            <span>مجموع الثابتة:</span>
            <span id="totalFixedDisplay" class="font-bold text-amber-400">0 DH</span>
          </div>
        </div>
      </div>

      <!-- النتائج -->
      <div class="grid grid-cols-2 md:grid-cols-4 gap-3">
        <div class="card p-4 text-center">
          <p class="text-xs text-slate-400">مبلغ الادخار الشهري</p>
          <p id="savingAmountDisplay" class="text-xl font-extrabold text-emerald-400 mt-1">0 DH</p>
        </div>
        <div class="card p-4 text-center">
          <p class="text-xs text-slate-400">المتبقي للصرف اليومي</p>
          <p id="remainingDisplay" class="text-xl font-extrabold text-blue-400 mt-1">0 DH</p>
        </div>
        <div class="card p-4 text-center">
          <p class="text-xs text-slate-400">ميزانية يوم العمل</p>
          <p id="workDayBudgetDisplay" class="text-xl font-extrabold text-slate-100 mt-1">0 DH</p>
        </div>
        <div class="card p-4 text-center">
          <p class="text-xs text-slate-400">ميزانية يوم العطلة</p>
          <p id="offDayBudgetDisplay" class="text-xl font-extrabold text-purple-400 mt-1">0 DH</p>
        </div>
      </div>

      <!-- المتتبع اليومي -->
      <div class="card p-5 space-y-3">
        <h3 class="font-bold text-lg">المتتبع اليومي ووضع الإنقاذ</h3>
        <div class="flex flex-wrap gap-3 items-end">
          <div class="flex-1 min-w-[140px]">
            <label class="text-xs text-slate-400">كم صرفت اليوم؟ (DH)</label>
            <input id="todaySpentInput" type="number" min="0" value="0" class="input-box mt-1" />
          </div>
          <div class="flex-1 min-w-[140px]">
            <label class="text-xs text-slate-400">الأيام المتبقية في الشهر</label>
            <input id="daysLeftInput" type="number" min="1" max="31" value="15" class="input-box mt-1" />
          </div>
          <button onclick="checkToday()" class="btn-primary">احسب الحالة</button>
        </div>
        <div id="todayResult" class="text-sm p-3 rounded-lg bg-slate-900 text-slate-300 hidden"></div>
      </div>
    </main>

    <!-- الملف الشخصي -->
    <section id="profileSection" class="card p-6 hidden space-y-4 max-w-lg mx-auto">
      <h3 class="text-lg font-bold text-blue-400">بيانات حسابي</h3>
      <div class="space-y-2 text-sm">
        <p><span class="text-slate-400">الاسم:</span> <span id="profName" class="font-bold"></span></p>
        <p><span class="text-slate-400">تاريخ الميلاد:</span> <span id="profBirth" dir="ltr" class="font-bold"></span></p>
        <p><span class="text-slate-400">رقم الهاتف:</span> <span id="profPhone" dir="ltr" class="font-bold"></span></p>
        <p><span class="text-slate-400">البريد الإلكتروني:</span> <span id="profEmail" dir="ltr" class="font-bold"></span></p>
      </div>
      <div class="pt-4 border-t border-slate-800 flex gap-3">
        <button onclick="deleteMyAccount()" class="px-4 py-2 rounded-lg bg-red-700 hover:bg-red-600 text-white text-sm font-bold">حذف حسابي نهائياً</button>
      </div>
    </section>
  </div>

  <script>
    const USERS_KEY = 'salary_app_users_v1';
    const SESSION_KEY = 'salary_app_session_v1';
    let currentUser = null;

    function getUsers() {
      return JSON.parse(localStorage.getItem(USERS_KEY) || '{}');
    }
    function saveUsers(users) {
      localStorage.setItem(USERS_KEY, JSON.stringify(users));
    }

    function switchAuthTab(tab) {
      document.getElementById('authError').classList.add('hidden');
      if (tab === 'login') {
        document.getElementById('loginForm').classList.remove('hidden');
        document.getElementById('registerForm').classList.add('hidden');
        document.getElementById('tabLogin').className = 'flex-1 py-2 rounded-lg text-sm font-bold bg-blue-600 text-white';
        document.getElementById('tabRegister').className = 'flex-1 py-2 rounded-lg text-sm font-bold text-slate-400';
      } else {
        document.getElementById('loginForm').classList.add('hidden');
        document.getElementById('registerForm').classList.remove('hidden');
        document.getElementById('tabRegister').className = 'flex-1 py-2 rounded-lg text-sm font-bold bg-blue-600 text-white';
        document.getElementById('tabLogin').className = 'flex-1 py-2 rounded-lg text-sm font-bold text-slate-400';
      }
    }

    function showError(msg) {
      const el = document.getElementById('authError');
      el.textContent = msg;
      el.classList.remove('hidden');
    }

    function handleRegister(e) {
      e.preventDefault();
      const email = document.getElementById('regEmail').value.trim().toLowerCase();
      const users = getUsers();
      if (users[email]) return showError('هذا البريد الإلكتروني مسجل مسبقاً.');

      users[email] = {
        name: document.getElementById('regName').value.trim(),
        birth: document.getElementById('regBirth').value,
        phone: document.getElementById('regPhone').value.trim(),
        email,
        password: document.getElementById('regPassword').value,
        data: { salary: 4000, savingPct: 20, workDays: 22, offDays: 8, offFactor: 1.5, expenses: [] }
      };
      saveUsers(users);
      localStorage.setItem(SESSION_KEY, email);
      loadApp(email);
    }

    function handleLogin(e) {
      e.preventDefault();
      const email = document.getElementById('loginEmail').value.trim().toLowerCase();
      const pass = document.getElementById('loginPassword').value;
      const users = getUsers();
      if (!users[email] || users[email].password !== pass) {
        return showError('البريد الإلكتروني أو كلمة المرور غير صحيحة.');
      }
      localStorage.setItem(SESSION_KEY, email);
      loadApp(email);
    }

    function loadApp(email) {
      const users = getUsers();
      if (!users[email]) return logout();
      currentUser = email;
      const u = users[email];
      document.getElementById('authScreen').classList.add('hidden');
      document.getElementById('appScreen').classList.remove('hidden');
      document.getElementById('userNameDisplay').textContent = u.name;
      document.getElementById('profName').textContent = u.name;
      document.getElementById('profBirth').textContent = u.birth;
      document.getElementById('profPhone').textContent = u.phone;
      document.getElementById('profEmail').textContent = u.email;

      document.getElementById('salaryInput').value = u.data.salary;
      document.getElementById('savingPctInput').value = u.data.savingPct;
      document.getElementById('workDaysInput').value = u.data.workDays;
      document.getElementById('offDaysInput').value = u.data.offDays;
      document.getElementById('offFactorInput').value = u.data.offFactor;
      renderExpenses();
      saveAndCalc();
    }

    function showSection(sec) {
      document.getElementById('dashboardSection').classList.toggle('hidden', sec !== 'dashboard');
      document.getElementById('profileSection').classList.toggle('hidden', sec !== 'profile');
    }

    function logout() {
      localStorage.removeItem(SESSION_KEY);
      currentUser = null;
      document.getElementById('appScreen').classList.add('hidden');
      document.getElementById('authScreen').classList.remove('hidden');
    }

    function deleteMyAccount() {
      if (!confirm('هل أنت متأكد من حذف حسابك وجميع بياناتك نهائياً؟')) return;
      const users = getUsers();
      delete users[currentUser];
      saveUsers(users);
      logout();
    }

    function addExpense() {
      const name = document.getElementById('expName').value.trim();
      const amount = parseFloat(document.getElementById('expAmount').value);
      if (!name || isNaN(amount) || amount <= 0) return;
      const users = getUsers();
      users[currentUser].data.expenses.push({ name, amount });
      saveUsers(users);
      document.getElementById('expName').value = '';
      document.getElementById('expAmount').value = '';
      renderExpenses();
      saveAndCalc();
    }

    function removeExpense(i) {
      const users = getUsers();
      users[currentUser].data.expenses.splice(i, 1);
      saveUsers(users);
      renderExpenses();
      saveAndCalc();
    }

    function renderExpenses() {
      const users = getUsers();
      const list = document.getElementById('expensesList');
      list.innerHTML = '';
      users[currentUser].data.expenses.forEach((exp, i) => {
        list.innerHTML += `<li class="flex justify-between items-center bg-slate-900 px-3 py-2 rounded-lg">
          <span>${exp.name}</span>
          <div class="flex items-center gap-3">
            <span class="font-bold text-slate-200">${exp.amount} DH</span>
            <button onclick="removeExpense(${i})" class="text-red-400 hover:text-red-300 text-xs">حذف</button>
          </div>
        </li>`;
      });
    }

    function saveAndCalc() {
      if (!currentUser) return;
      const salary = parseFloat(document.getElementById('salaryInput').value) || 0;
      const savingPct = parseFloat(document.getElementById('savingPctInput').value) || 0;
      const workDays = parseInt(document.getElementById('workDaysInput').value) || 0;
      const offDays = parseInt(document.getElementById('offDaysInput').value) || 0;
      const offFactor = parseFloat(document.getElementById('offFactorInput').value) || 1;
      document.getElementById('factorLabel').textContent = offFactor + 'x';

      const users = getUsers();
      users[currentUser].data = { ...users[currentUser].data, salary, savingPct, workDays, offDays, offFactor };
      saveUsers(users);

      const totalFixed = users[currentUser].data.expenses.reduce((s, x) => s + x.amount, 0);
      const savingAmount = salary * (savingPct / 100);
      const remaining = Math.max(0, salary - totalFixed - savingAmount);
      const totalWeight = workDays + (offDays * offFactor);
      const workDayBudget = totalWeight > 0 ? remaining / totalWeight : 0;
      const offDayBudget = workDayBudget * offFactor;

      document.getElementById('totalFixedDisplay').textContent = totalFixed.toFixed(0) + ' DH';
      document.getElementById('savingAmountDisplay').textContent = savingAmount.toFixed(0) + ' DH';
      document.getElementById('remainingDisplay').textContent = remaining.toFixed(0) + ' DH';
      document.getElementById('workDayBudgetDisplay').textContent = workDayBudget.toFixed(0) + ' DH';
      document.getElementById('offDayBudgetDisplay').textContent = offDayBudget.toFixed(0) + ' DH';
    }

    function checkToday() {
      const spent = parseFloat(document.getElementById('todaySpentInput').value) || 0;
      const daysLeft = parseInt(document.getElementById('daysLeftInput').value) || 1;
      const budgetText = document.getElementById('workDayBudgetDisplay').textContent;
      const budget = parseFloat(budgetText) || 0;
      const diff = budget - spent;
      const box = document.getElementById('todayResult');
      box.classList.remove('hidden');

      if (diff >= 0) {
        box.innerHTML = `<span class="text-emerald-400 font-bold">ممتاز!</span> وفّرت اليوم <strong>${diff.toFixed(0)} DH</strong> يمكنك إضافتها لحصالة الادخار.`;
      } else {
        const deficit = Math.abs(diff);
        const perDay = deficit / daysLeft;
        box.innerHTML = `<span class="text-amber-400 font-bold">وضع الإنقاذ:</span> تجاوزت الميزانية بـ <strong>${deficit.toFixed(0)} DH</strong>. لتعويض العجز، قلّل مصروفك اليومي بمقدار <strong>${perDay.toFixed(1)} DH</strong> خلال الأيام الـ ${daysLeft} المتبقية.`;
      }
    }

    // تسجيل دخول تلقائي إذا كانت هناك جلسة محفوظة
    const savedSession = localStorage.getItem(SESSION_KEY);
    if (savedSession) loadApp(savedSession);
  </script>
</body>
</html>
