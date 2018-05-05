# Welcome to the Pomo wiki!

## Here are some cool features we've implemented

### Backend

**On the web security front**

Great care was taken to ensure:
   * authenticated user sessions could only occur over HTTPS
   * after authentication on the server side, user data was sanitized to prevent accidental logging or disclosure
   * passwords were salted and hashed for numerous rounds using a variant of the Blowfish algorithm, the current industry standard of hashing algorithms designed for hashing passwords
   * session cookies expire if inactive for a reasonable duration of time
   * rate limiting was established to help mitigate denial of service attacks
   * measures were taken to reduce the possibility of cross-site request forgery and scripting
   * all user input was sanitized before exposing directly to the database

#### Tools

1. User authentication/password storage, implemented with:
    * passport
    * passport-local
    * bcryptjs

2. Session management, implemented with:
    * express-session
    * redis
    * connect-redis

3. Other tools:
    * helmet
    * csurf
    * express-limiter