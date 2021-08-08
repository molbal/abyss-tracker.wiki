# Flexible Fit Hash

FFH is the main way in the Abyss Tracker groups similar fits together that is useful for merging fits for stats or matching 3rd party fits with existing Abyss Tracker fits.

## Methodology
We start with an EFT file such as this:
```
[Gila, Easy passive Gila]

Drone Damage Amplifier II
Drone Damage Amplifier II
Drone Damage Amplifier II

Caldari Navy Large Shield Extender
Caldari Navy Large Shield Extender
Caldari Navy Large Shield Extender
Adaptive Invulnerability Shield Hardener II
Adaptive Invulnerability Shield Hardener II
Federation Navy 10MN Afterburner

Rapid Light Missile Launcher II, Caldari Navy Nova Light Missile
Rapid Light Missile Launcher II, Caldari Navy Nova Light Missile
Rapid Light Missile Launcher II, Caldari Navy Nova Light Missile
Rapid Light Missile Launcher II, Caldari Navy Nova Light Missile
Medium Ghoul Compact Energy Nosferatu

Medium Core Defense Field Purger II
Medium Core Defense Field Purger II
Medium Core Defense Field Purger II


Republic Fleet Valkyrie x2
Republic Fleet Valkyrie x2
Valkyrie II x2
Valkyrie II x2
Valkyrie II x2
```

First we take its first line and extract the ship name between the opening `]` character and the first comma `,` in this case it will be `Gila`

## Abyss Tracker implementation
Its calculated this way (https://github.com/molbal/abyss-tracker/blob/master/app/Http/Controllers/EFT/FitHelper.php#L184). This is the reference implementation.

```php
function getFitFFH(string $eft): string {
    return DBCacheController::remember("hash_links", md5($eft), function() use ($eft) {
        $lines = explode("\n", trim($eft));
        $first_line = array_shift($lines);
        $ship = explode(",", explode("[", $first_line,2)[1], 2)[0];
        $modules = [];
        foreach ($lines as $line) {
            $line = trim($line);
            if ($line == "") {
                continue;
            }
            $line = explode(',', $line, 2)[0];
            if (preg_match('/^.+x\d{0,4}$/m', $line)) {
                $words = explode(' ', $line);
                $last = array_pop($words);
                $line = implode(" ", $words);
            }
            try {
                $itemId = $this->getItemID($line);
                if (in_array($this->getItemSlot($itemId), ["high", "mid", "low", "rig"])) {
                    $modules[] = $itemId;
                }
            }
            catch (NotAnItemException $ignored) {}
        }
        sort($modules);
        $str = $ship . ";" . implode(";", $modules);
        return md5($str);
    });
}
```


