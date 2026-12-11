# H & SC team meeting rota

An older Shiny prototype for logging who chaired and took minutes at team meetings, then suggesting the next two people based on how often and how recently they served.

- [InOut/app.R](InOut/app.R) is the Shiny entry point; [InOut/functions.R](InOut/functions.R) contains the rota and logging logic.
- The app reads and writes `InOut/log.rds`. [set-up.R](set-up.R) seeds the original roster and **overwrites** that file. Use a separate copy and a dummy roster if revisiting the code.

This is a local prototype, not a current rota or a shared meeting log.
