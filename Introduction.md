
# Introduction

This article introduces the basic concepts behind viewser, which should give
you a good idea about both basic usage, and the creative potential in viewser
and ViEWS 3. 

ViEWS 3 and its 
[client application](https://en.wikipedia.org/wiki/Client%E2%80%93server_model) 
viewser is a system for retrieving data from the views database. ViEWS 3 lets
users retrieve data
[declaratively](https://en.wikipedia.org/wiki/Declarative_programming), meaning
that users don't have to perform or even understand the various lower-level
processes needed to produce a certain dataset. The goal is to let users simply
state what they want, and have the system produce it on the fly.

Consider an analogy: ViEWS 3 is very much like a weird restaurant. You, the
diner, is invited to help write the menu, or request whatever has been ordered
by other diners. You order meals through viewser, which acts as your liaison to
the kitchen, where everything is prepared. As a client, you don't have to worry
about having enough tooling or staff to complete whatever you order.  As a
bonus, the menu becomes a valuable written record of whatever great meals you
and the other diners have come up with. 

<img src="img/kitchen.png" width=400 height=400 alt="ViEWS 3 like a kitchen">

This leaves you to focus on more important things than "cooking": The data you
need is provided without a lot of fuss, which lets you spend time doing
modelling or other interesting things with the data instead. This is the main
goal of ViEWS 3; to leave you with less to worry about.

## Querysets and operations

A queryset corresponds to a dataset. It describes a set of ordered lists of
operations that are performed to create each column in the dataset. Each
ordered list consists of zero or more transforms, and ends with a retrieval
operation, where data is fetched from a data source.

Defining each column as an ordered list of operations is not a new concept; it
is often applied by systems that handle big data, such as
[Spark](https://spark.apache.org/), and the [Dask](https://dask.org/) python package. 
Describing operations ahead of time, and sending them all at once to a compute
engine (in this case, ViEWS 3) makes it possible to optimize parts of the
process through parallelization, chunking, caching, et cetera.

In the case of ViEWS 3, operations are passed from the viewser client to ViEWS
3, and then performed on a server. This has two main advantages:

1. Users don't need very powerful computers
2. Each computation only needs to happen once ([memoization](https://en.wikipedia.org/wiki/Memoization#:~:text=In%20computing%2C%20memoization%20or%20memoisation,the%20same%20inputs%20occur%20again.))

The second point is the main performance driver for ViEWS 3: Whenever some user
has requested a given computation, such as a 1-length spatial lag of ged
events, the result is stored for future retrieval on the ViEWS 3 server. This
makes the system incredibly fast for even heavy, long-running computations on
subsequent calls.  Since the base data used by views 3 is either discrete
(submitted data) or has infrequent updates, this strategy works very well for
us.

With this, the restaurant analogy breaks down, unless you have a vivid
imagination: Consider a restaurant where each meal is only prepared once, and
is magically duplicated each time another order comes in. Luckily, with
computers, this kind of convenience doesn't require magic.
