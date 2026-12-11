# Contributor guidance

Use `cargo test --locked` and then `cargo test --locked -- --ignored` with FFmpeg and FFprobe installed. Use synthetic audio fixtures. Preserve input files and any existing destination until export completes and validates.
