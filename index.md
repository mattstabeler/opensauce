---
layout: default
title: Matt's Open Sauce - Recipes and Brewing
---

## Welcome to Matt's Open Sauce recipes

These are my collected recipes for cooking and brewing. 


## Food

- [Yorkshire Puddings](recipes/Yorkshire_Puddings) 
- [Sourdough Loaf](recipes/Sourdough_Loaf)
  - [Sourdough Starter](recipes/Sourdough_Starter)

- [Rustic Batons](recipes/Rustic_Batons)
- [Little chocolate brioche croissants](recipes/Little_Chocolate_Brioche_Croissants)

### Brewing

- [How to Brew Beer](brewing/How_to_Brew_Beer)
- [How Much to Sparge](brewing/How_Much_To_Sparge)

### Beer Recipes

- [English Ale Recipe](brewing/Simple_English_Ale)
- [Cherry Wine](brewing/Cherry_Wine)
- [Ben's Over-Hopped IPA](brewing/Bens_Overhopped_IPA)
- [Stout Recipe](brewing/Stout)
- [English Ale Recipe](brewing/English_Ale)
- [Shere Drop, Surrey Hills clone](brewing/Shere_Drop_Clone)
- [East India 1868 IPA](brewing/1868_IPA)
- [Toast Ale Chocolate Stout](brewing/Toast_Chocolate_Stout) - uses bread
- [Juicy Hazy IPA](brewing/Juicy_Hazy_IPA)


## Blog

<ul>
  {% for post in site.posts %}
    <li>
      <a href="{{ post.url }}">{{ post.title }}</a>
    </li>
  {% endfor %}
</ul>
