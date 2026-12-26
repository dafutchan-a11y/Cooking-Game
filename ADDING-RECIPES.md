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
  "steps": [ { "do": "gather" }, { "do": "measure", "what": "flour", "amount": "1 1/4 cups", "tools": ["1/4 cup"], "gabe": { "start": 2 } } ]
}
```

- `dish` is the picture at the end: `pancakes`, `soup` or `sandwich`.
- Ingredient `look` is one of: `bag`, `jar`, `can`, `carton`, `stick`, `egg`, `onion`, `leaf`, `steak`, `lemon`, `bottle`.
- `decoys` are extra things on the shelf that are not on the card: `pepper`, `lemon`, `sugar`, `milk`, `rice`, `honey`, `ketchup`, `cinnamon`. Up to 9 shelf items show as big tiles, 10 or more as small tiles.
- Any step can have `"card"` (the big line), `"note"` (the small line) and `"after"` (what it says when the step is finished).

## The kinds of step

| `do` | What the child does | What to fill in |
|---|---|---|
| `gather` | Taps every ingredient on the shelf | nothing |
| `measure` | Scoops without seeing a total, then checks in the jug | `what`, `amount`, `tools`, `gabe` |
| `count` | Adds whole things (eggs, bay leaves), then checks | `what`, `n`, and the ingredient needs `one` and `many` |
| `stir` | Draws circles | `vessel` (`bowl`, `pan`, `pot`), `from` (colours before), `to` (colour after), `turns`, optional `chunks` colour, optional `"shape": "dough"` |
| `pour` | Swipes down | `color`, `from` and `to` (labels), `target` (`bowl`, `pan`, `pot`, `strainer`) |
| `chop` | Swipes down to cut | `item` (`onion`, `steak`), `cuts` |
| `fold` | Swipes up | `n` |
| `poke` | Taps the dough | `n` |
| `sprinkle` | Swipes across | `n` |
| `wait` | Watches a short time-lapse | `scene` (`rise`, `oven`, `pan`, `slowcooker`), `seconds` (10 at most), optional `clock` and `minutes`, `go` (button label), `during`, optional question |
| `fry` | Cooks and flips | `item` (`pancake` with `count` and `pour`, or `steak` with `salt`) |
| `pick` | Taps things to lift them out | `n`, `color` |
| `blend` | Presses and holds | `color`, `to`, `chunks` |
| `ask` | Answers a question | `lily` and `gabe` (see below) |
| `build` | Taps layers in order | `layers`, each with `id`, `name`, `look` (`bread-bottom`, `steak-slices`, `bread-top`, `pancake`, `butter`) |

The finished-dish screen is added automatically.

## Measuring

- `amount` is what the card says, typed plainly: `"1 1/4 cups"`, `"3 tbsp"`, `"1/2 tsp"`. A made-up unit also works: `"1 1/2 cans"` with `"tools": ["1/2 can"]`.
- `tools` are the only clean scoops. This is where the math comes from.
  - One scoop: `"2 cups"` with `["1/4 cup"]` means 8 scoops.
  - Two scoops: `"1 1/4 cups"` with `["1 cup", "1/4 cup"]` means she has to combine them.
  - A different unit: `"3 tbsp"` with `["1 tsp"]`. The game puts up a Kitchen Fact note (1 tablespoon = 3 teaspoons) by itself.
- `gabe` sets up the easier version. His card shows whole scoops, and `start` is how many are already in the bowl.
  - `start` below the target: "How many more?"
  - `start` above the target: "Oops, too many went in."
  - `start` 0: plain counting.
  - With two scoops, name his with `"tool": "1/4 cup"`.

## Questions

```json
{ "do": "ask", "card": "The card says 3 cups of chicken stock.",
  "lily": { "ask": "1 cup went into the skillet. How many cups are left?", "options": ["1", "2", "3"], "answer": "2", "nudge": "3 cups in all. Take away the 1 you used.", "show": { "look": "cup", "groups": [3], "used": 1 } },
  "gabe": { "ask": "...", "options": ["1", "2", "3"], "answer": "2", "nudge": "..." } }
```

- `nudge` is what the game says after a wrong tap.
- `show` draws things to count: `look` is `pancake` or `cup`, `groups` is how many in each group.
- A `wait` step can carry the same `lily` and `gabe` questions. They are asked before the timer starts.
- For clock questions, give the step a `"clock": "5:40"` and add `"readClock": true` to the question. The question should not say the time. After one wrong tap a Clock hint button appears and tells her what the clock says.
