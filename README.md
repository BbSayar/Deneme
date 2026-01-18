# gitGraph
   commit
   branch develop
   checkout develop
   commit
   branch feature/login-page
   checkout feature/login-page
   commit
   commit
   checkout develop
   merge feature/login-page
   branch release/v1.0
   checkout release/v1.0
   commit
   checkout main
   merge release/v1.0
   tag "v1.0"
