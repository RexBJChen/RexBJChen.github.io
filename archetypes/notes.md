---
title: "《{{ replace .File.ContentBaseName `-` ` ` }}》"
bookTitle: "{{ replace .File.ContentBaseName `-` ` ` }}"
author: ""
date: {{ .Date }}
draft: true
shelf: "{{ dateFormat `2006` .Date }} 讀過"
rating: 4
tags: []
# cover: "images/books/xxx.jpg"   # 書封（選填，沒有就顯示書名方框）
---

一句話說說這本書給你的感覺。

## 讓我改變做法的一段

> 引用書裡的句子

為什麼這段對你有用。

## 我實際改了什麼

具體的行動。
