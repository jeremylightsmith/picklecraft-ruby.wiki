This is how to use picklecraft-ruby.

# Basics

## Get a connection

```ruby
require_relative '../../lib/picklecraft'

p = Picklecraft.client::Client.new(server: 'flarion.local', verbose: true, exit_on_error: true)
```

## Place a block

To place a glass block at x,y,z of 200, 300, -500:

```ruby
p.place_block(type: 'glass', position: [200, 300, -500])
```

the 'type' will be one of [Block Types](https://minecraft-ids.grahamedgecombe.com/) (look at the names that start with "minecraft:")

## Place many blocks

To fill all the space from one point to another with water:

```python
p.place_blocks(type: 'water', from: [200, 300, -500], to: [300, 100, -600])
```

## Place blocks in a line

Given a position and rotation, you can place a line of blocks:

```
p.place_blocks_in_line(type: 'iron_ore', position: [100, 200, 300], rotation: 194.55, length: 5)
```

To place 20 blocks in the direction a player is looking:

```
p.place_blocks_in_line(type: 'iron_ore', position: player.position, rotation: player.rotation[1], length: 20)
```

## Get all players

```ruby
players = p.players

=> [#<Player rotation=[-27.59996, 54.59968], name="jeremy", id=6403, position=[58.99160603028287, 72.0, -160.79038296196083]>]
```

## Get specific player

```ruby
player = p.player(name: 'jeremy')

=> #<Player rotation=[-27.59996, 54.59968], name="jeremy", id=6403, position=[58.99160603028287, 72.0, -160.79038296196083]>
```

To get position information for that player:

```
player.position
=> [100.50084227348208, 68.0, -128.58622119695713]

player.x
=> 100

player.y
=> 68

player.z
=> -128
```

## Get nearby entities

```ruby
entities = p.nearby_entities(player_name: 'jeremy', range: 20)

=> => [
  {"rotation"=>[0.0, 144.65784], "name"=>"Skeleton", "id"=>1547, "position"=>[102.94159925548978, 52.0, -116.88061295634945]}, 
  {"rotation"=>[0.0, 269.92163], "name"=>"Zombie", "id"=>1417, "position"=>[112.88471024118915, 71.0, -126.49907592295955]}
]
```

# Recipes

## Place a block above a player's head

```ruby
player = p.player name: 'jeremy'
x,y,z = player['position']
p.place_block 'GLASS', x: x, y: y + 2, z: z
```