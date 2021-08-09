# Flexible Fit Hash

FFH is the main way in the Abyss Tracker groups similar fits together that is useful for merging fits for stats or matching 3rd party fits with existing Abyss Tracker fits.

## Methodology
We start with an EFT file such as this, and trim it  from whitespace in the beginning and the end of it:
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

Then iterate through the remaining lines and:

- Trim whitespace from each line's start and end
- Skip empty lines
- Remove cargo charges such as `, Caldari Navy Nova Light Missile` 
- Skip all items that does not go in the `"high", "mid", "low", "rig"` slots
- Remove plural markers such as `x1000` 

After the input is 'clean' we take each item's IDs and create an array of them. Next step is sorting the IDs in ascending order, and concatenating it with the ship name using semicolons `;` so it looks like this:

`Gila;1877;1877;1877;1877;2281;2281;4405;4405;4405;15766;16505;31812;31812;31812;31930;31930;31930`

Next, we take its md5 hash and we are done:

`e892eac7e0c39ec6cb683211aed4f40a`

## Example implementation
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

## Related API endpoints

### Filter fits using FFH

The https://abyss.eve-nt.uk/docs/#list-fits list fits endpoint accepts a `flexibleFitHash` parameter, that filters fits with FFH, as expected.

### Get FFH of a fit

The https://abyss.eve-nt.uk/docs/#get-a-single-fit endpoint returns the fit's `FFH`, calculated by the Abyss Tracker.

### Make the Abyss Tracker calculate the hash

The Abyss Tracker can calculate the FFH from the EFT for you: https://abyss.eve-nt.uk/docs/#calculate-flexible-fit-hash

## FAQ

**Why does the pre-hash FFH contains the ship's NAME and but the ID of the modules?**

I forgot why I made it like this, probably I made a mistake and it stayed this way.



**Does it really work?**

Yes, it does, it powers the 'almost identical fits' section:

![](https://i.imgur.com/FlSzIJ5.png)