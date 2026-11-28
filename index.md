---
layout: default
title: Beranda
---

# Blognya Masrosid

Catatan belajar **Typst** dan hal-hal terkait.

## Daftar Tulisan

<ul>
  {% for post in site.posts %}
    <li>
      <span>{{ post.date | date: "%Y-%m-%d" }}</span> —
      <a href="{{ post.url | relative_url }}">{{ post.title }}</a>
    </li>
  {% endfor %}
</ul>
