Welcome to the doh wiki!

# F.A.Q 

## How to enable GPU access in container?
Try adding **one** of these lines to your `dohrc.toml` main section:
```toml
run_extra_args = ["--runtime nvidia"] # Variant 1
run_extra_args = ["--gpus=all"]       # Variant 2
```
