# Common problems and errors

**Problem:** Connector doesn't show up in connectors list

**Solution:** Make sure that all connectors have unique `Id` attributes.
___

**Error:** `Object reference not set to an instance of an object. Insert values failed.`

**Solution:** Make sure that all the parsers (JsonPath, Xpath etc.) have unique `Id` attributes.
___

**Error:** `Failed to compile [...]`

**Solution:** Scroll down to the bottom of the error window. You'll see a list of specific errors you need to fix.

![Failed to compile](https://i.imgur.com/BJEN7cy.png)
___

**Error:** `No overload for method 'Write' takes 0 arguments`

**Solution:** Check if you have improperly placed eta (`@`) symbol in your `Fetch.Url`, `Compute` and `RazorFunctions` blocks. If you meant to use it as a symbol and not as an operator (for example if you want retrieve URL such as `www.mysite.com/customer=my@email.com`, escape it with another `@` symbol. In this example, the URL would have to be written as `www.mysite.com/customer=my@@email.com`
___

**Error:** `Index was outside the bounds of the array`

**Solution:** If you're using `Select.Connector`, check that the `Select.IdField` and `Select.NameField` attribute values match the `Id` attributes of parsers in the hidden connector.
___
**Error:** `Value cannot be null. Parameter name: key`

**Solution** Make sure that all of the elements that should have Ids, have them.


Experiencing a problem not listed here? Make a post [on our forum](http://community.seotoolsforexcel.com/) and we'll help you solve it.