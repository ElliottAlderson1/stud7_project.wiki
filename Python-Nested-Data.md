**Useful Files**

[nested_data.py](uploads/6f24b5b483930d8f5184aa29702d3d37/nested_data.py)

[if_else_user_input.py](uploads/92ea826567bb8f5218ec5dc89297ebbd/if_else_user_input.py)

[loops_and_ranges.py](uploads/4fab383567ab46e30aa4cb5f33ecf40e/loops_and_ranges.py)

**Procedures/Commands**

Nested lists and dictionaries example below:
```
nested_data = [
     {
          'name': 'Alice',
          'age': 30,
          'email': alice@example.com
     },
     {
          'name': 'Bob'
          'age': 25
          'email': 'bob@example.com'
     }
]

print("Nested Data Example:")
for person in nested_data:
     print(f"Name: {person['name']}")
     print(f"Age: {person['age']}")
     print(f"Email: {person['email']}")
     print()
```