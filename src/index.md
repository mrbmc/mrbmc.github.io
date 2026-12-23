---
layout: layout.html
bodyclass: home
title: Design & Product Leadership
description: Brian McConnell is a design executive and product leader with a background as a founder, product manager, and engineer. He builds design practices that deliver real business outcomes.
eleventyExcludeFromCollections: false
cssfile: "css/pages/home.css"
hidefooter: false
---

{% section "masthead","full-bleed" %}

# Design executive and product leader who builds design practices that deliver real business outcomes.{.blur-in}

<!-- * [Portfolio](/portfolio/)
* [How I Work](/about/)
* [Blog](/blog/)

{.blur-in .nav #mininav} -->

{% endsection %}

## Work{.full-bleed .blur-in}

{% include "_project-list.md", 
	collection: collections.work, 
	count:6,
	id: "projects", 
	class: "full-bleed blur-in",
	summary: false %}
