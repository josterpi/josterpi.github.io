---
title: Gas Calculator
url: /small-websites/gascalc/
aliases: [/gascalc/, /gascalc.html]
---
<style>
p {
    font-family: sans-serif;
    font-size: 1.3em;
    margin-bottom: 1em;
}
label {
    display: inline-block;
    width: 6em;
}
input {
    width: 6em;
    height: 1.7em;
}
#content a {
    padding-left: 10px;
    text-decoration: none;
}
#content a:visited {
    color: var(--link-color);
}
.solved {
    background-color: var(--solved-color);
}

</style>
<script>
function $(id) {
    return document.getElementById(id);
}
function get_values() {
    var values = {
        mpg: $("mpg").value,
        price: $("price").value,
        miles: $("miles").value,
        total: $("total").value
    };
    return values;
}
function highlight(anchor) {
    $("mpg").className = "";
    $("price").className = "";
    $("miles").className = "";
    $("total").className = "";
    $(anchor).className = "solved";
}
function solve(for_id, formula) {
    return function() {
        var result = $(for_id);
        var v = get_values();
        result.value = Math.round(formula(v) * 100) / 100;
        if (for_id === "price" || for_id === "total")
            result.value = Number.parseFloat(result.value).toFixed(2)
        highlight(for_id);
        return false
    }
}
total = solve("total", function(v) { return v.miles / v.mpg * v.price });
miles = solve("miles", function(v) { return v.total * v.mpg / v.price });
price = solve("price", function(v) { return v.total * v.mpg / v.miles });
mpg = solve("mpg", function(v) { return v.miles * v.price / v.total });

window.onload = function() {
    $("solve-total").onclick = total;
    $("solve-miles").onclick = miles;
    $("solve-price").onclick = price;
    $("solve-mpg").onclick = mpg;
};
</script>
<p><label for="mpg">MPG:</label><input type="number" name="mpg" id="mpg" tabindex=1><a href="#mpg" id="solve-mpg">Solve</a></p>
<p><label for="price">Price of gas:</label><input type="number" name="price" id="price" tabindex=2><a href="#price" id="solve-price">Solve</a></p>
<p><label for="miles">Miles:</label><input type="number" name="miles" id="miles" tabindex=3><a href="#miles" id="solve-miles">Solve</a></p>
<p><label for="total">Total cost:</label><input type="number" name="total" id="total" tabindex=4><a href="#total" id="solve-total">Solve</a></p>

