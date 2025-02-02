## General commands


## Expbuild

permission `exp.command.build` \

Aliases : `exp`

Commande : \
/expbuild info -> send message with plugin version, discord and wiki link \
/expbuild reload -> reload config file and lang file


## Timelapse

Permission : `exp.command.timelapse`

Commande : `/timelapse <start/stop/resume> [block/tick] [shape destroy block] [mask]`

Example : \
`/timelapse start 5 cylinder stone` -> deconstructs the build with a cylinder effect removing 5 blocks per tick \
`/timelapse stop` -> stop deconstruction

Possible deconstruction form : \
creasing, diagonal, random_diagonal, cylinder, spiral, random, circle, square_sweep, inverse_diagonal, inverse_cylinder, inverse_spiral, random

## AreaTimer

Permission : `exp.command.areatimer`

Command : `/areatimer <create/delete/info/stop/resume> <area_name>`

Example : ```/areatimer create my_new_project```, ```/areatimer info my_new_project```

This command allows you to define a zone using a WE selection.
Then the plugin will count the time you spend in this zone.

This can be very practical when you want to estimate the time spent on a project,
Or charge a commission for the time spent on it !

<img src="https://imgur.com/e3KSKvK.png" title="Image_1" alt="deco" width="50%">

## Convertslab

Permission : `exp.command.convertslab`

Command : `convertslab`

This command converts double slabs to blocks.
