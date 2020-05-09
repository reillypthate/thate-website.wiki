# About [ReillyThate.com](reillythate.com)
I believe that a well-constructed personal website will enable me to control my online narrative, demonstrate my broad skill set, and share my ideas, all while allowing me to develop my web development skills.

## Features
My website will primarily host my portfolio, my blog, and a contact form.

### Portfolio
All the work I've done academically, professionally, or for self-enrichment will be hosted in my online portfolio, which will be curated as the quality of my work continues to improve.
Each project will have a set of blog post(s) that are either directly related (as an individual reflection or as a series of reflections) or indirectly related (as similar in scope or topic).
My academic projects will be associated with their respective courses and institutions, while my self-enrichment projects will be associated with skills or topics.

### Blog
My blog will be a catch-all for topics ranging from professional workflows to opinion pieces. In addition to the specialized work I'll have in my portfolio, I'll be able to develop my voice as a writer professionally and creatively.

## Context
My personal website began with a static file structure, but I wanted to delve into back-end development. This repository contains the files and code I use to dynamically build my personal website.
I continue to host [my personal site](http://reillythate.com/) statically on Amazon Web Services to keep the costs down. 

## Goals
### Content Management System (CMS)
I want to have a solid CMS behind my website. While I currently have a working CMS that lets me perform basic tasks (like creating new blog posts or editing project details), I envision the ultimate CMS allowing me as much control over the content as possible. For example, specialized projects like JavaScript programs may require uniquely-defined web pages or modules that my current blog editor isn't equipped to manage.

### Dynamic-to-Static Conversion
While static hosting is cost-efficient, it increasingly tedious as the site grows. Without an automated dynamic-to-static conversion technique, I must convert each page individually. I will write a simple program that runs through the dynamic file structure, replicates server-generated HTML code from each file into a static file structure, and updates the links according to the static file structure.