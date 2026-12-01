# Hi there, I'm Adir Tamam! 👋

I am a Software Engineer and Computer Science graduate from Bar-Ilan University. I build applications end to end - React and React Native clients on Node.js and Express APIs - and the systems underneath them: concurrent C++ servers on Linux, custom memory pools and binary protocols over raw TCP.

- I am passionate about the full depth of the server side - from REST API design, authentication and data modeling, down to custom memory pools, POSIX threading in C++ and binary protocols over raw TCP.
- I thrive on the problems that only surface under sustained load: race conditions, allocation on the hot path, and throughput bottlenecks traced to root cause.

## 🚀 About Me

- 🎓 **Education:** B.Sc. in Computer Science from Bar-Ilan University (2026).
- 🛠️ **Experience:** Backend services end to end - REST API design, JWT authentication, data modeling and MongoDB - alongside Linux system programming, multithreaded server design, manual memory management and binary protocol design.
- 🎯 **Looking for:** Junior Software engineering roles.
- 🎖️ **Background:** Served as a Network Administrator in the IDF, owning communications infrastructure for 200+ users in a live operational environment and diagnosing faults to root cause rather than to a workaround.
- 🌍 **Languages:** Native Hebrew and fluent English.

## 💻 Technical Toolbox

| Category | Technologies |
| --- | --- |
| **Languages** | C++, C, Java, Python, Bash, TypeScript, JavaScript, SQL |
| **Backend & APIs** | Node.js, Express.js, REST API Design, JWT Authentication, Data Modeling, MongoDB, Client-Server Architecture |
| **Linux & Systems** | POSIX Threads & Sockets, Multithreading & Concurrency, Race-Condition Analysis, Manual Memory Management, Custom Memory Pools, CMake/Make |
| **Networking & Protocols** | TCP/IP, Sockets, Binary Protocol Design, Packet Framing, Parsing & Serialization |
| **Full-Stack & Mobile** | Native Android (Java), React.js, Expo / React Native |
| **Specialized** | Debugging & Profiling (GDB, Valgrind), Advanced Systems Programming (Grade: 100), Project Workshop (Grade: 96), C Programming (Grade: 93), Advanced Algorithms (Grade: 90), Databases (Grade: 90), Docker, CI/CD |

## 🛠️ Featured Projects


**[Video Platform - Android & Web Clients](#)**

- **Tech:** Android (Java), React, Node.js, Express, MongoDB.
- **Impact:** Built a native Android client against a REST API that also serves a React web client, holding one API contract across two very different consumers. Split recommendations into a separate service behind a custom TCP protocol, with a fallback path that keeps the platform serving video when that service is unavailable.

**[CogniMentor - Research Platform](https://github.com/AdirTamam1/CogniMentor)**

- **Tech:** TypeScript, Node.js, Express, MongoDB, Python, OpenCV, Tesseract.
- **Impact:** Built the entire backend of an end-to-end research platform now operated by research staff themselves - data models, JWT authentication, and the exercises and live-mediation APIs. Engineered a declarative rule engine that validates exercise sequences through composable board operations, so new puzzle types require new operations rather than new validation code, and implemented content-addressed deduplication using an FNV-1a fingerprint over canonicalized state, making duplicate prevention a database guarantee.

**[Multithreaded In-Memory Key-Value Store](#)**

- **Tech:** C++, C, Linux, POSIX Sockets, Python, CMake.
- **Impact:** Built a multithreaded server handling concurrent client access over POSIX sockets, replacing general-purpose allocation with custom memory pools sized to the workload to take allocation off the request hot path. Designed a length-prefixed binary protocol over raw TCP with framing, parsing and serialization implemented end to end, and built a Python stress-test suite covering thread safety, memory integrity and malformed input to locate throughput bottlenecks.

## 📫 Let's Connect!

- **LinkedIn:** [linkedin.com/in/adir-tamam1](https://www.linkedin.com/in/adir-tamam1/)
- **Email:** [adirtamam50@gmail.com](mailto:adirtamam50@gmail.com)
