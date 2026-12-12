<h1 align="center">Hey, I'm Khaled Hihi 👋</h1>
<p align="center">
  <strong>Backend &amp; Systems Developer</strong><br>
  1337 Coding School · 42 Network · Morocco 🇲🇦
</p>
<p align="center">
  <a href="https://khaledhihi.me/"><strong>Portfolio ↗</strong></a> &nbsp; · &nbsp;
  <a href="https://github.com/KhaledHihi?tab=repositories">Browse my repositories</a>
</p>

## 👨‍💻 About me

I started out writing C and C++ at 1337. Building a shell taught me how Linux connects processes. Building an IRC server made me curious about how one process can keep up with dozens of conversations at once.

These days I build APIs with **TypeScript and NestJS**. I like tracing a request from the socket to the database, especially when something unexpected happens along the way. What if two requests try to use the same verification code? What happens to an active session when someone changes their password?

**I'm looking for a backend engineering internship in Morocco** where I can work on APIs, databases and networked services.

## 🛠️ Languages & tools

**Languages**

![C, C++, Python, JavaScript, TypeScript and Bash](https://skillicons.dev/icons?i=c,cpp,python,js,ts,bash)

**Backend & databases**

![Node.js, NestJS and MySQL](https://skillicons.dev/icons?i=nodejs,nestjs,mysql)

**Infrastructure & development**

![Linux, Docker, NGINX, Git, GitHub and VS Code](https://skillicons.dev/icons?i=linux,docker,nginx,git,github,vscode)

## 🚀 Featured projects

### [Transcendence](https://github.com/mrfoxGN/transcendence) · Collaborative workspace

`TypeScript` `NestJS` `TypeORM` `MySQL`

I worked on the backend with a team, focusing on account security. I added email verification and two-factor authentication, including limits on how often users can request a new verification code.

One design decision I enjoyed working through was how to sign users out across devices after a password change. We store a version number with each account and include it in the JWT. Changing the password increments that number, so the next request with an older token fails the version check.

### [IRC](https://github.com/KhaledHihi/IRC) · Multi-client chat server

`C++98` `TCP/IP` `epoll`

I built an IRC server that handles multiple clients using non-blocking sockets. The server uses `epoll` to find out which sockets are ready for I/O. That lets it respond to an active conversation while other clients sit idle.

### [Inception](https://github.com/KhaledHihi/-Inception) · Containerized WordPress deployment

`Docker Compose` `NGINX` `WordPress` `MariaDB`

I set up three services inside a Linux virtual machine. NGINX handles incoming web traffic, WordPress runs the application and MariaDB stores its data. I used Docker Compose to define how the containers start and communicate.

## 🧩 More projects from 1337

| Project | What I learned |
| :--- | :--- |
| [MiniShell](https://github.com/KhaledHihi/MiniShell) | How a shell runs commands, connects processes with pipes and redirects file descriptors. |
| [Philosophers](https://github.com/KhaledHihi/philosophers) | How the order in which threads acquire mutexes can lead to deadlock. |
| [Cub3D](https://github.com/KhaledHihi/Cub3D) | How to cast rays across a 2D map and use wall distances to render a first-person view. |

## 🔍 What I'm exploring now

- How the Node.js event loop handles network I/O compared with the `epoll` loop in my IRC server.
- How to use conditional SQL updates to keep concurrent requests from overwriting each other's work.
- How to validate uploaded files when their contents disagree with their extension or MIME type.
