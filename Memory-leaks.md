Investigate this!

```
def main():
    for ii in range(N_CASES):
        k = 3.986004362330e5
        r0 = np.random.uniform(-R_BASE, R_BASE, 3)
        r = np.random.uniform(-R_BASE, R_BASE, 3)
        tof = np.random.uniform(1000.0, TOF_BASE)

        #solutions = [sol for sol in vallado._lambert(k, r0, r, tof, True, 35, 1e-8)]  # It never works
        solutions = [sol for sol in izzo._lambert(k, r0, r, tof, 0, 35, 1e-8)]


if __name__ == '__main__':
    
    t_start = time.process_time()
    print(main())
    t_end = time.process_time()
    print((t_end - t_start), N_CASES / (t_end - t_start))
```

If instead of saving it to a variable it returns, there is no memory leak.