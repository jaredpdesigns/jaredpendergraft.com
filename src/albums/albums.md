---
pagination:
  data: albums
  size: 1
  alias: yearData
permalink: "albums/{{ yearData.year }}/"
title: Jared Pendergraft
description: My favorite albums from {{ yearData.year }}
pageClass: albums
layout: albums.webc
---

<header class="flow__flex flow__align--block-center flow__align--inline-between flow__flex--wrap flow__gap--m">

# Favorite Albums

<albums-view webc:nokeep></albums-view>

</header>

<albums-nav :albums="albums" :current-year="yearData.year" webc:nokeep></albums-nav>

<section class="albums albums--grid flow__align--block-start flow__grid flow__grid--columns-auto flow__gap--m">
<album webc:for="(album, index) of yearData.albums" :album="album" webc:nokeep></album>
</section>
