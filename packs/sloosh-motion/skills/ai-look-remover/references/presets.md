# Preset filters

These are the filters AI Look Remover writes for its own presets, unchanged. Source: https://github.com/saitec/ai-look-remover, a fork of https://github.com/promptmastery/ai-look-remover by Prompt Mastery, MIT License (copy in LICENSE.txt beside this file).

Pass one whole line to ffmpeg as the -vf value.

### Subtle film

```
eq=contrast=0.94:saturation=0.88:gamma=1.01,curves=all='0/0.03 0.25/0.2525 0.5/0.495 0.75/0.7461 1/0.96',colorbalance=rs=-0.02:gs=0.012:bs=0.015:rm=-0.012:gm=0.006,gblur=sigma=0.5,noise=alls=6:allf=t
```

### Neutral real

```
eq=contrast=0.9:saturation=0.84:gamma=1.02,curves=all='0/0.04 0.25/0.27 0.5/0.495 0.75/0.7316 1/0.95',colorbalance=gs=0.006:gm=0.004,gblur=sigma=0.5,noise=alls=6:allf=t
```

### Balanced

```
eq=contrast=0.9:saturation=0.82:gamma=1.03,curves=all='0/0.045 0.25/0.2737 0.5/0.495 0.75/0.729 1/0.945',colorbalance=rs=-0.026:gs=0.016:bs=0.018:rm=-0.016:gm=0.008:rh=-0.006,gblur=sigma=0.55,noise=alls=6.5:allf=t
```

### Faded, more colour

```
eq=contrast=0.87:saturation=0.9:gamma=1.03,curves=all='0/0.055 0.25/0.2813 0.5/0.4975 0.75/0.7276 1/0.94',colorbalance=rs=-0.025:gs=0.015:bs=0.02:rm=-0.01:gm=0.005:rh=-0.008,gblur=sigma=0.6,noise=alls=7:allf=t
```

### Faded film

```
eq=contrast=0.86:saturation=0.78:gamma=1.04,curves=all='0/0.06 0.25/0.295 0.5/0.495 0.75/0.7125 1/0.93',colorbalance=rs=-0.03:gs=0.02:bs=0.02:rm=-0.02:gm=0.01:rh=-0.01,gblur=sigma=0.6,noise=alls=7:allf=t
```

### Deep blacks

```
eq=contrast=0.9:saturation=0.8:gamma=1.02,curves=all='0/0.025 0.25/0.2438 0.5/0.4825 0.75/0.7341 1/0.94',colorbalance=rs=-0.03:gs=0.02:bs=0.02:rm=-0.02:gm=0.01:rh=-0.01,gblur=sigma=0.6,noise=alls=7:allf=t
```

