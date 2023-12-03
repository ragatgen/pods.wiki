kubectl top pods -l app=cpu-consumer  --sort-by=cpu --no-headers | head -n 1 | awk '{print $1}'  # to get pods comnsuming CPU
