# Hi, I'm Khaled Hihi 👋

**Backend & systems developer** · 1337 (42 Network) · Morocco  
[Portfolio](https://khaledhihi.me/) · [All repositories](https://github.com/KhaledHihi?tab=repositories)

I started with C and C++, building a shell and an IRC server. Now I build APIs with TypeScript and NestJS. I still like following a request all the way from the network socket to the database, especially when two requests arrive at the same time.

**I'm looking for a backend engineering internship in Morocco.**

## Selected projects

### [Transcendence](https://github.com/mrfoxGN/transcendence) · TypeScript, NestJS, TypeORM, MySQL

I worked on the backend of a collaborative workspace app. My contributions included email verification and two-factor authentication. One problem I worked through was how to invalidate existing sessions after a password change. The backend increments a version number on the user record so it can reject older tokens.

### [IRC](https://github.com/KhaledHihi/IRC) · C++98, Linux, TCP

An IRC server that handles multiple clients with non-blocking sockets. It uses `epoll` to track which connections are ready for I/O, so one idle client doesn't hold up the others.

### [Inception](https://github.com/KhaledHihi/-Inception) · Docker Compose, NGINX, WordPress, MariaDB

I set up a WordPress site inside a virtual machine, splitting the web server, application and database into separate containers.

## More systems projects

| Project | What I explored |
| --- | --- |
| [MiniShell](https://github.com/KhaledHihi/MiniShell) | How a shell connects processes with pipes and redirects input and output |
| [Philosophers](https://github.com/KhaledHihi/philosophers) | How threads coordinate access to shared resources with mutexes |
| [Cub3D](https://github.com/KhaledHihi/Cub3D) | How raycasting turns a 2D map into a first-person view |
