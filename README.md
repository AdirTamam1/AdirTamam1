# Hi there, I'm Adir Tamam! 👋

I am a Software Engineer and Computer Science graduate from Bar-Ilan University. I work at two levels and move between them: concurrent C++ servers on Linux, custom memory pools and binary protocols over raw TCP, and full-stack applications built end to end - React and React Native clients on Node.js and Express APIs.

- I like owning a feature across the whole path it travels: from the screen a user touches, through the API and the data model, down to how memory is allocated when the request arrives.
- I thrive on the problems that only surface under sustained load: race conditions, allocation on the hot path, and throughput bottlenecks traced to root cause.

## 🚀 About Me

- 🎓 **Education:** B.Sc. in Computer Science from Bar-Ilan University (2026).
- 🎯 **Looking for:** Junior software engineering roles.
- 🎖️ **Background:** Served as a Network Administrator in the IDF, running day-to-day support and fault diagnosis for a network serving 200+ users, and working each fault to root cause rather than to a workaround.
- 🌍 **Languages:** Native Hebrew and fluent English.

## 💻 Technical Toolbox

| Category | Technologies |
| --- | --- |
| **Languages** | C++, C, Python, TypeScript, JavaScript, Java, SQL, Bash |
| **Linux & Systems** | POSIX Threads & Sockets, Multithreading & Concurrency, Race-Condition Analysis, Manual Memory Management, Custom Memory Pools, CMake/Make |
| **Networking & Protocols** | TCP/IP, Sockets, Binary Protocol Design, Packet Framing, Parsing & Serialization |
| **Backend & APIs** | Node.js, Express.js, REST API Design, JWT Authentication, Data Modeling, MongoDB, Client-Server Architecture |
| **Frontend & Mobile** | React.js, Expo / React Native, Native Android (Java) |
| **Tooling & Quality** | Debugging & Profiling (GDB, Valgrind), Automated Testing, Git, Docker, CI/CD |

**Selected grades:** Advanced Systems Programming 100 · Project Workshop 96 · C Programming 93 · Advanced Algorithms 90 · Databases 90

## 🛠️ Featured Projects

**[CogniMentor - Research Platform](https://github.com/AdirTamam1/CogniMentor)**

- **Tech:** TypeScript, Node.js, Express, MongoDB, React Native, Python, OpenCV, Tesseract.
- **What I built:** The entire backend of an end-to-end research platform now operated by research staff themselves - data models, JWT authentication, and the exercises and live-mediation APIs. Engineered a declarative rule engine that validates exercise sequences through composable board operations, so new puzzle types require new operations rather than new validation code, and implemented content-addressed deduplication using an FNV-1a fingerprint over canonicalized state, making duplicate prevention a database guarantee.

**Multithreaded In-Memory Key-Value Store**

- **Tech:** C++, C, Linux, POSIX Sockets, Python, CMake.
- **What I built:** A multithreaded server handling concurrent client access over POSIX sockets, replacing general-purpose allocation with custom memory pools sized to the workload to take allocation off the request hot path. Designed a length-prefixed binary protocol over raw TCP with framing, parsing and serialization implemented end to end, and built a Python stress-test suite covering thread safety, memory integrity and malformed input to locate throughput bottlenecks.

**Video Platform - Android & Web Clients**

- **Tech:** Android (Java), React, Node.js, Express, MongoDB.
- **What I built:** A native Android client against a REST API that also serves a React web client, holding one API contract across two very different consumers. Split recommendations into a separate service behind a custom TCP protocol, with a fallback path that keeps the platform serving video when that service is unavailable.

## 📫 Let's Connect!

- **LinkedIn:** [linkedin.com/in/adir-tamam1](https://www.linkedin.com/in/adir-tamam1/)
- **Email:** [adirtamam50@gmail.com](mailto:adirtamam50@gmail.com)
