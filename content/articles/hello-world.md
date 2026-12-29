---
title: "Refactoring Laravel PHP in Rust and Go"
description: "Finding major compute cost savings and preventing overload on key server resources by migrating some scheduled jobs to run in Rust and Go"
date: 2026-12-29
kind: project
tags: [laravel, "laravel rust", refactor, "software rearchitecture"]
draft: true
devto: false
---
It's been a little over a month since the release of both Laravel Rust and Laravel Go. I've been wanting to find a good use case to take something into deployment using one of the frameworks to put them to the test. Because both language rewrites of the framework are nascent, the surrounding ecosystem does not really exist yet, so I took great care in ensuring that I could embark on a rewrite that wouldn't be dependency heavy.\
\
The first opportunity I discovered was a job that was making 3 http calls per record it processed. This suffered from lack of concurrency, which Go was a dream candidate for a rewrite. All packages in the job lifecycle were 1st or 2nd party, and logically, it all followed a fairly simple supply chain
