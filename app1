const STORAGE_KEY = 'habit-tracker-v1';

const form = document.querySelector('#habit-form');
const input = document.querySelector('#habit-name');
const list = document.querySelector('#habit-list');
const summary = document.querySelector('#summary');
const itemTemplate = document.querySelector('#habit-item-template');

/** @type {{id:string,name:string,createdAt:string,completedDates:string[]}[]} */
let habits = loadHabits();

function loadHabits() {
  try {
    const saved = localStorage.getItem(STORAGE_KEY);
    if (!saved) return [];
    const parsed = JSON.parse(saved);
    return Array.isArray(parsed) ? parsed : [];
  } catch {
    return [];
  }
}

function saveHabits() {
  localStorage.setItem(STORAGE_KEY, JSON.stringify(habits));
}

function todayKey() {
  const now = new Date();
  return `${now.getFullYear()}-${String(now.getMonth() + 1).padStart(2, '0')}-${String(
    now.getDate()
  ).padStart(2, '0')}`;
}

function completedCountToday() {
  const today = todayKey();
  return habits.filter((habit) => habit.completedDates.includes(today)).length;
}

function updateSummary() {
  const done = completedCountToday();
  if (!habits.length) {
    summary.textContent = 'No habits yet.';
    return;
  }

  summary.textContent = `${done}/${habits.length} completed today`;
}

function streakForHabit(habit) {
  if (!habit.completedDates.length) return 0;

  const completed = new Set(habit.completedDates);
  let streak = 0;
  const cursor = new Date();

  while (true) {
    const key = `${cursor.getFullYear()}-${String(cursor.getMonth() + 1).padStart(2, '0')}-${String(
      cursor.getDate()
    ).padStart(2, '0')}`;

    if (!completed.has(key)) break;
    streak += 1;
    cursor.setDate(cursor.getDate() - 1);
  }

  return streak;
}

function renderHabits() {
  list.innerHTML = '';

  if (!habits.length) {
    const empty = document.createElement('li');
    empty.textContent = 'Add your first habit to get started.';
    list.append(empty);
    updateSummary();
    return;
  }

  const today = todayKey();

  habits.forEach((habit) => {
    const node = itemTemplate.content.firstElementChild.cloneNode(true);
    const nameEl = node.querySelector('.habit-item__name');
    const metaEl = node.querySelector('.habit-item__meta');
    const markBtn = node.querySelector('.mark-btn');
    const deleteBtn = node.querySelector('.delete-btn');

    const isDoneToday = habit.completedDates.includes(today);
    const streak = streakForHabit(habit);

    nameEl.textContent = habit.name;
    metaEl.textContent = `Current streak: ${streak} day${streak === 1 ? '' : 's'}`;
    markBtn.dataset.completed = isDoneToday;
    markBtn.textContent = isDoneToday ? 'Completed today' : 'Mark done today';

    markBtn.addEventListener('click', () => {
      if (isDoneToday) {
        habit.completedDates = habit.completedDates.filter((date) => date !== today);
      } else {
        habit.completedDates = [...habit.completedDates, today];
      }

      saveHabits();
      renderHabits();
    });

    deleteBtn.addEventListener('click', () => {
      habits = habits.filter((h) => h.id !== habit.id);
      saveHabits();
      renderHabits();
    });

    list.append(node);
  });

  updateSummary();
}

form.addEventListener('submit', (event) => {
  event.preventDefault();
  const name = input.value.trim();
  if (!name) return;

  habits = [
    {
      id: crypto.randomUUID(),
      name,
      createdAt: new Date().toISOString(),
      completedDates: []
    },
    ...habits
  ];

  saveHabits();
  renderHabits();
  form.reset();
  input.focus();
});

renderHabits();
