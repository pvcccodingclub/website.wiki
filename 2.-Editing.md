Now it's time to start editing!

## Starting the preview server

Open a terminal (**Terminal > New Terminal**)  if you don't have one.

Run:
```
npm run dev
```

It will give you a URL. Open this in your browser. Now every time you make a change, you will immediately see it update.



## Writing HTML

Our website, like all modern ones, uses a framework — in our case, it's **Astro**. Looking at the source code can feel overwhelming at first, but it becomes beautifully simple when you break it down.

The most important thing to know is that all **pages** go in the **src/pages/** folder. And those **pages** can import two things: **layouts** and **components**.

For example:

### pages/index.astro

```
---
import BasicPage from '../layouts/BasicPage.astro';
---

<BasicPage title="Homepage">
    <p>Welcome to our homepage!</p>
</BasicPage>
```

This page imports the **BasicPage** **layout**:

### layouts/BasicPage.astro

```
---
import Header from '../components/Header.astro`;
const { title } = Astro.props;
---

<head>
    <title>{title}</title>
</head>
<body>
    <Header />
    <slot />
</body>
```

Take a look back at **pages/index.astro**.\
Notice in the `<BasicPage>` element that the `title="..."`  goes into the `{title}` variable, and the HTML inside goes into `<slot />`.

Also, this layout imports the **Header** **component**:

### components/Header.astro

```
<div>
    <a href="/">Home</a>
    <a href="/about">About</a>
</div>
```

Components are perfect for things that get reused a lot. And since they also support variables and slots, the uses are pretty much limitless.

### That's it!

**Astro** really is that simple at its core. Yet as you continue using it, you will notice more and more of its features and see just how powerful it is. Continue exploring the source code and/or reading the [Astro docs](https://docs.astro.build/en/basics/project-structure/), and don't hesitate to ask [@ryangarber](/ryangarber) for help.

## Writing text

Astro is great, but not everyone wants to write HTML all the time. To make it easier for people to write lots of text, Astro also supports **Markdown** — the same language that Discord messages use.

The only difference is that Astro's Markdown also supports variables. For example, here's a blog post that would go in **src/content/blog/**:

```
---
title: "Explaining Variables"
description: "Variables that go in between the ---s."
datePublished: "November 21 2025"
---

### My thoughts

Markdown is the _best_! It makes formatting text **so** easy.

Go [here](https://commonmark.org/help/) to learn more about it.
```

This would become a blog post titled "**Explaining Variables**" with this text:

> ### My thoughts
> 
> Markdown is the _best_! It makes formatting text **so** easy.
>
> Go [here](https://commonmark.org/help/) to learn more about it.



## Hosting files

If you need to upload a file to the website, use the **src/public/** folder. Files there will be served at the **root** (**/**).

For example, say you upload a logo to **src/public/logo.png**. It will then be available at **/logo.png**:

`<img src="/logo.png" alt="Logo">` (HTML)\
`![Logo](/logo.png)` (Markdown)