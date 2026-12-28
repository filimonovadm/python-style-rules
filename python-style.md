# Python style

Apply these rules to all new Python code. Where they say nothing, follow PEP 8 and the style of the
project.

## Limits

- Code: 79 characters. Comments and docstrings: 72.
- Strings use single quotes. Use double quotes only for docstrings and for text with an apostrophe.

## Wrapping calls

Use the first form that fits into 79 characters. Never mix the forms.

```python
def notify(user: User) -> None:
    # 1. One line. If it fits, do not wrap it.
    send_email(user, subject, body)

    # 2. All arguments on the second line, the bracket at the end of it,
    #    no comma before the bracket.
    send_email(
        user, subject, body, attachments=files, reply_to=support_address)

    # 3. One argument per line, a comma after the last one, the bracket on
    #    its own line.
    send_email(
        user,
        subject,
        body,
        attachments=files,
        reply_to=support_address,
        retry_policy=RetryPolicy(attempts=3),
    )
```

The arguments are 4 spaces deeper than the line with the call.

## Wrapping definitions

The same three forms, but the arguments are **8** spaces deeper than `def`. This separates them from
the body.

```python
def load_orders(
        path: Path, currency: str, since: date | None = None) -> list[Order]:
    return parse(path.read_text(), currency, since)


class Shop:
    def add_order(
            self,
            customer: Customer,
            items: list[Item],
            discount: Decimal | None = None,
    ) -> Order:
        return self._save(Order(customer, items, discount))
```

## Comprehensions

One line only if the variable is one letter and there is no `if`. Otherwise one part per line.

```python
squares = [x * x for x in numbers]

paid = [
    order.total
    for order in orders
    if order.is_paid
]
```

## Logging

Give the values to the logger as arguments. Do not use f-strings.

```python
log.info('Loaded %s orders from %s', count, path)
```

## Design

- Prefer functions. Write a class only when data and behaviour belong together.
- Write a docstring only if the name and the types do not explain enough.

## Existing code

- Do not reformat code that you were not asked to reformat.
- Do not run `ruff format` or `black` on code in this style: they undo form 2 and the 8 spaces.
- If the project uses ruff, run `ruff check`. Do not add ruff to a project without it, and do not
  change its settings without asking.
- Add `# noqa` or `# type: ignore` only with a reason.
