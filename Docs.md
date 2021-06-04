This is how to use picklecraft-ruby.

# Get a connection

```
p = Picklecraft::Client.new(server: 'flarion.local', verbose: true)
```

# Place a block

```
p.place_block(type: 'GLASS', x: 200, y: 300, z: -500)
```

# Get all players

```
players = p.players
```

# Get specific player

```
player = p.player(name: 'mikalightsmith')
```

# Get nearby entities

```
entities = p.nearby_entities(player_name: 'mikalightsmith', range: 20)
```