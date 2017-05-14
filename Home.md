# Create documentation
- `doxygen Doxyfile`
- Push to S3: `s3cmd put -r docs/html/* s3://docs.jumper.io/ulogger/`
