# PolyglotPath

Structure of the project

/project-root
│
├── index.php                  # Entry point (routes requests)
├── .env                       # Config: DB creds, OpenAI API key
├── composer.json              # Dependencies (if using Composer)
│
├── app/
│   ├── Controllers/
│   │   ├── UserController.php
│   │   ├── ExerciseController.php
│   │   ├── ProgressController.php
│   │   └── AIController.php
│   │
│   ├── Models/
│   │   ├── User.php
│   │   ├── Word.php
│   │   ├── Mistake.php
│   │   ├── Progress.php
│   │   └── Exercise.php
│   │
│   ├── Services/
│   │   ├── AIService.php       # Wrapper for OpenAI API calls
│   │   └── LearningEngine.php  # Adaptive task selection logic
│   │
│   └── Helpers/
│       ├── db.php              # PDO DB connection
│       └── auth.php            # Auth/session helpers
│
├── views/
│   ├── layout.php              # Base layout (header/footer)
│   ├── dashboard.php
│   ├── exercise.php
│   ├── profile.php
│   └── auth/
│       ├── login.php
│       └── register.php
│
├── public/
│   ├── css/
│   │   └── style.css           # Minimalist UI
│   ├── js/
│   │   └── main.js             # Small interactivity
│   └── assets/                 # Icons, badges, sounds
│
└── storage/
    ├── logs/                   # Error & API logs
    └── cache/                  # Cached prompts/results
