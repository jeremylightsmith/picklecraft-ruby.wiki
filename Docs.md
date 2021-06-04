This is how to use picklecraft-ruby.

# Basics

## Get a connection

```ruby
p = Picklecraft::Client.new(server: 'flarion.local', verbose: true)
```

## Place a block

```ruby
p.place_block(type: 'GLASS', x: 200, y: 300, z: -500)
```

the 'type' will be one of [[Block Types]]

## Get all players

```ruby
players = p.players

=> [{"rotation"=>[-4.4999704, -351.89972], "name"=>"jeremy", "id"=>1121, "position"=>[100.50084227348208, 68.0, -128.58622119695713]}]
```

## Get specific player

```ruby
player = p.player(name: 'jeremy')

=> {"rotation"=>[-4.4999704, -351.89972], "name"=>"jeremy", "id"=>1121, "position"=>[100.50084227348208, 68.0, -128.58622119695713]}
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