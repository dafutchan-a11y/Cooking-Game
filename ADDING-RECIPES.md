# Adding a recipe to Sous Chef

The game (`index.html`) never changes when you add a recipe. Each recipe is one file in the `recipes` folder.

## The three things to do

1. Put the recipe file in `recipes/`, for example `recipes/banana-bread.json`.
2. Add its name (without `.json`) to `recipes/list.json`. The order in that list is the order in the recipe box.
3. Optional: put photos of the real card in `recipes/cards/` and name them in the recipe's `"cards"` list.

If a recipe file has a mistake, the game does not break. That recipe shows "This recipe needs fixing" in the recipe box, with the step number and what is wrong.

The quickest way to make a new recipe file is to give Claude a photo of the card together with this page and one existing recipe file as an example.

## What a recipe file looks like

```json
{
  "title": "Buttermilk Pancakes",
  "source": "Mom's card. From At Home with Lynn Crawford.",
  "makes": "Makes 11 to 12 pancakes",
  "cards": ["cards/buttermilk-pancakes-1.jpg"],
  "dish": "pancakes",
  "ingredients": {
    "flour": { "short": "Flour", "name": "all-purpose flour", "look": "bag", "color": "#F6F0E0", "card": "1¼ cups all-purpose flour" }
  },
  "decoys": ["pepper"],
  "steps": [ { "do": "gather" }, { "do": "measure", "what": "flour", "amount": "1 1/4 cups" } ]
}
```

- `dish` is the picture at the end: `pancakes`, `soup`, `sandwich`, `cookies`, `pasta`, `noodles` or `quesadilla`. A `soup` can also take `dishTop`, a list of toppings (`avocado`, `sourcream`, `cheese`). A `soup` can take a `dishColor`, and `dishChunks` (a list of colours) to make it a stew.
- Ingredient `look` is one of: `bag`, `jar`, `can`, `carton`, `box`, `stick`, `egg`, `onion`, `garlic`, `carrot`, `potato`, `leaf`, `steak`, `meat`, `shrimp`, `cheese`, `bellpepper`, `mushroom`, `tomato`, `corn`, `avocado`, `chicken`, `tortilla`, `greenonion`, `sprouts`, `lemon`, `bottle`.
- `decoys` are extra things on the shelf that are not on the card: `pepper`, `lemon`, `sugar`, `milk`, `rice`, `honey`, `ketchup`, `cinnamon`. Up to 9 shelf items show as big tiles, 10 to 12 as small tiles, and 13 to 16 as smaller ones.
- Any step can have `"card"` (the big line), `"note"` (the small line) and `"after"` (what it says when the step is finished).

## The kinds of step

| `do` | What the child does | What to fill in |
|---|---|---|
| `gather` | Taps every ingredient on the shelf | nothing |
| `measure` | Scoops without seeing a total, then checks in the jug | `what`, `amount` (the game picks the scoop), optional `tools` and `gabe` to pin them |
| `count` | Adds whole things (eggs, bay leaves), then checks | `what`, `n`, and the ingredient needs `one` and `many` |
| `stir` | Draws circles | `vessel` (`bowl`, `pan`, `pot`), `from` (colours before), `to` (colour after), `turns`, optional `chunks` colour with `chunksTo` (the colour they turn), optional `noodles` colour, optional `"shape": "dough"` |
| `pour` | Swipes down | `color`, `from` and `to` (labels), `target` (`bowl`, `pan`, `pot`, `strainer`) |
| `chop` | Swipes down to cut | `item` (`onion`, `garlic`, `carrot`, `potato`, `pepper`, `mushroom`, `tomato`, `greenonion`, `chicken`, `steak`), `cuts`, optional `color`, optional `"pieces": "slices"` |
| `fold` | Swipes up | `n` |
| `poke` | Taps the dough, or with `"look": "cookies"` drops spoonfuls on a baking sheet | `n` |
| `sprinkle` | Swipes across | `n`, optional `over` (`pot`, `pan`, `bowl`) with `color`, optional `"pepper": true`, optional `fleck` (the colour of the specks) |
| `squeeze` | Taps a lemon | `n`, `color` |
| `wait` | Watches a short time-lapse | `scene` (`rise`, `oven`, `pan`, `slowcooker`, `pressure`, `rack`), `seconds` (10 at most), optional `clock` and `minutes`, `go` (button label), `during`, optional question. An `oven` can bake `"food": "cookies"` or `"food": "flat"` (a folded tortilla). A `pan` can be a `"vessel": "pot"` and can `melt`, `puddle` or `boil` |
| `fry` | Cooks and flips | `item` (`pancake` with `count` and `pour`, `steak` with `salt`, or `noodles` for a crispy noodle nest) |
| `flat` | Works on a tortilla on a baking tray, one action per step | `act`: `line` (parchment), `lay`, `brush`, `flip`, `sprinkle`, `scoop`, `fold`. `sprinkle` and `scoop` take `n` and `"half": true` to keep to one half. `sprinkle` takes a `color`. `"toast": 1` or `2` browns it |
| `top` | Taps toppings onto a bowl, in any order | `color`, optional `chunks`, and `items`, each with `id`, `name`, `look` (`avocado`, `sourcream`, `cheese`) |
| `pick` | Taps things to lift them out | `n`, `color`, `look` (`leaf`, `beef`, `shrimp`), `things` (the word for them), optional `vessel` |
| `blend` | Presses and holds | `color`, `to`, `chunks` |
| `ask` | Answers a question | `lily` and `gabe` (see below) |
| `build` | Taps layers in order | `layers`, each with `id`, `name`, `look` (`bread-bottom`, `steak-slices`, `bread-top`, `pancake`, `butter`) |

The finished-dish screen is added automatically.

## Measuring

- `amount` is what the card says, typed plainly: `"1 1/4 cups"`, `"3 tbsp"`, `"1/2 tsp"`, `"1 1/2 lbs"`, `"10 ounces"`, `"600 g"`. A made-up unit also works: `"1 1/2 cans"`.
- That is all a measuring step needs. The game picks the clean scoop itself, and picks a different one the next time the recipe is played.
  - It only offers scoops that divide the amount evenly. 1½ cups can get the ½ or the ¼ cup, never the ⅓.
  - It keeps the count between 2 and 8 scoops.
  - Sometimes it offers two scoops to combine (1 cup and ¼ cup for 1¼ cups).
  - Now and then it offers a different unit (teaspoons for tablespoons, or tablespoons for ½ cup) and puts up a Kitchen Fact note by itself.
  - Pounds, ounces, grams and cans get halves, quarters or round numbers (600 g in 100s, 200s or 300s).
- In the easier mode the card shows whole scoops, and the number already in the bowl changes each play: some already in (how many more?), too many (how many come out?), or none (count them in).
- To pin a problem, add `"tools"`: `"tools": ["1/4 cup"]`, or two to combine: `"tools": ["1 cup", "1/4 cup"]`. To pin the easier mode, add `"gabe": { "tool": "1/4 cup", "start": 2 }`.
- A measuring step can have its own `"card"` line when the automatic one reads oddly.
- A measuring step can pin up a note with `"sticky"`, a short list of lines. The chili and the linguine use it for the beer and the wine: `"sticky": ["FOR COOKING ONLY", "Beer is for grown-ups.", "We cook with it.", "We never drink it."]`.

## Questions

```json
{ "do": "ask", "card": "The card says 3 cups of chicken stock.",
  "lily": { "ask": "1 cup went into the skillet. How many cups are left?", "options": ["1", "2", "3"], "answer": "2", "nudge": "3 cups in all. Take away the 1 you used.", "show": { "look": "cup", "groups": [3], "used": 1 } },
  "gabe": { "ask": "...", "options": ["1", "2", "3"], "answer": "2", "nudge": "..." } }
```

- `nudge` is what the game says after a wrong tap.
- A question can carry its own `card` line, so each child can see a different one.
- `show` draws things to count: `look` is `pancake`, `cup` or `dot`, `groups` is how many in each group.
- A `wait` step can carry the same `lily` and `gabe` questions. They are asked before the timer starts.
- For clock questions, give the step a `"clock": "5:40"` and add `"readClock": true` to the question. The question should not say the time. After one wrong tap a Clock hint button appears and tells her what the clock says.
