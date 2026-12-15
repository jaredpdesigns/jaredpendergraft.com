---
title: Jared Pendergraft
description: My favorite albums from {{ albums[0].year }}
pageClass: albums
layout: albums.webc
---

<header class="flow__flex flow__align--block-center flow__align--inline-between flow__flex--wrap flow__gap--m">

# Favorite Albums

<albums-view webc:nokeep></albums-view>

</header>

<albums-nav :albums="albums" :current-year="albums[0].year" webc:nokeep></albums-nav>

<section class="albums albums--list flow__align--block-start flow__grid flow__grid--columns-auto flow__gap--m">
<album webc:for="(album, index) of albums[0].albums" :album="album" webc:nokeep></album>
</section>
