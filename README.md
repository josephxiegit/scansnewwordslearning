# Scan Words Learning

A mobile-first web app that helps Chinese school students learn and review English vocabulary. Students open the app by scanning a QR code, work through word-learning and review sessions matched to their textbook edition, and can check their practice records and account progress.
扫码学单词：面向中小学生的英语词汇学习与复习移动端 Web 应用。学生扫码进入，按教材版本进行单词学习与复习，并可查看练习记录与账号进度。

## Features

- QR-code entry for students- Vocabulary learning and review flows, with textbook-edition support
- Practice records and student account data views
- Animated, game-like practice experience (GSAP) for young learners
- Mobile UI built with Vant components

## Tech stack

- Vue 3 + Vue Router
- Vite 6
- Vant 4, GSAP, qrcode
- Axios for the companion backend API

This repository is the frontend. It expects a backend API that provides student accounts, word lists and practice records.

## Getting started

npm install, then npm run dev for local development, npm run build for production.

## Maintainer

Maintained by Xie Gengzhe (@josephxiegit), an English teacher in Tianjin, China, who builds and runs this app for his own students' vocabulary practice.

## License

MIT
