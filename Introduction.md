
# Introduction

This article introduces the basic concepts behind viewser, which should give
you a good idea about both basic usage, and the creative potential in viewser
and ViEWS 3. 

Views 3 and its 
[client application](https://en.wikipedia.org/wiki/Client%E2%80%93server_model) 
viewser is a system for retrieving data from the views database. Views 3 lets
users retrieve data
[declaratively](https://en.wikipedia.org/wiki/Declarative_programming), meaning
that users don't have to perform or even understand the various lower-level
processes needed to produce a certain dataset. The goal is to let users simply
state what they want, and have the system produce it on the fly.

Consider an analogy: Views 3 is very much like a weird restaurant. You, the
diner, is invited to help write the menu, or request whatever has been ordered
by other diners. You order meals through viewser, which acts as your liaison to
the kitchen, where everything is prepared. As a client, you don't have to worry
about having enough tooling or staff to complete whatever you order.  As a
bonus, the menu becomes a valuable written record of whatever great meals you
and the other diners have come up with. 

<img src="img/kitchen.png" width=400 height=400 alt="Views 3 like a kitchen">

This leaves you to focus on more important things than "cooking": The data you
need is provided without a lot of fuss, which lets you spend time doing
modelling or other interesting things with the data instead. This is the main
goal of Views 3; to leave you with less to worry about.

## Querysets


