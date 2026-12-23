# Week 5 Assignment: Password Generator & Your Own Module

## Files

- `password_generator.py` imports Python's `random` and `string` modules and generates passwords of 8 and 12 characters.
- `helpers.py` defines `tables_needed()` using `math.ceil()` and `welcome()`. Its `if __name__ == "__main__":` block runs only when this file is executed directly.
- `main.py` imports `helpers` and demonstrates calling both functions from another file.

## Run the programs

Run these commands from this repository folder:

```bash
python password_generator.py
python main.py
python helpers.py
```

Expected output from `main.py`:

```text
Welcome to PLP, Amina!
8
4
```

Expected output from `helpers.py`:

```text
3
```

The passwords are randomly generated, so their values will change between runs. Their lengths should remain 8 and 12 characters.

## Screenshot evidence

Capture and submit:
1. Two separate runs of `password_generator.py` showing different passwords and the correct lengths.
2. `main.py` running and showing the three expected output lines.
3. `helpers.py` running on its own and showing `3`.

Screenshots must be captured from the user's own Python terminal; they are not fabricated or represented by this repository's source files.
