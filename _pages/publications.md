---
layout: page
permalink: /publications/
title: Publications
description: Peer-reviewed papers and work under review.
nav: true
nav_order: 1
---

Also listed on [Google Scholar](https://scholar.google.com/citations?user=a9ULJp4AAAAJ).

{% include bib_search.liquid %}

<div class="publications">

<h2 class="bibliography">Under review</h2>

{% bibliography --query @unpublished --group_by none %}

{% bibliography --query !@unpublished %}

</div>
