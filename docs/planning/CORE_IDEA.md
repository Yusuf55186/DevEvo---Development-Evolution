Dev Evo - Development Evolution
Dev Evo is an application that motivates developers to track their own technical skills and knowledge through gamified experience.

MVP Scope:

Must have features
FR-01	Authentication	Register, login and logout
FR-02	Custom tasks	Create and manage personal tasks
FR-03	Challenges	Browse predefined development challenges
FR-04	Difficulty engine	Automatically classify task difficulty
FR-05	Task completion	Mark tasks as completed
FR-06	XP engine	Calculate and award XP
FR-07	Level engine	Calculate developer level
FR-08	Dashboard	Display XP, level and task progress
FR-09	History	Display completed tasks and XP earned

Buisness Rules:
- A user cannot complete another user's private task.
- A completed task cannot generate XP a second time.
- Editing a completed task cannot change previously awarded XP.
- XP rewards are determined by the difficulty assigned at completion.
- Every XP award must have a corresponding transaction record.
- Level calculations must be deterministic.
- Predefined challenges are managed by DevEvo, not individual users.