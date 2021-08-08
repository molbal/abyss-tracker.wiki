# Flexible Fit Hash

FFH is the main way in the Abyss Tracker groups similar fits together

Its calculated this way:

```php
/**
 * Gets a fit hash that is very similar
 *
 * @param string $eft
 *
 * @return string
 */
public function getFitFFH(string $eft): string {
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



TODO FINISH THIS PAGE ONCE THE KID IS ASLEEP SO PROBABLY NEVER