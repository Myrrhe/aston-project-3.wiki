# Les bots

## Un peu de lecture :

[Eval really is dangerous](https://nedbatchelder.com/blog/201206/eval_really_is_dangerous.html)

## Socat

**Container side :**

```socat -dd SYSTEM:progA TCP-LISTEN:3344,forever,reuseaddr```

**Host side :**

```socat -/!/!STDOUT TCP:localhost:3344```
