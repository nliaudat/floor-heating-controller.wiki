heating_channel_tanh.yaml

This is a sigmoid like function to increase the difference between target temperature and real temperature in valve positioning.

It's a improvement mainly to decrease time in cooling mode as it's always 0 for valve position.
Very few underfloor heating as a real cooling mode for summer (injecting cold water).

It also decreased the mean heating time

The additionnal parameter is : 
`tanh_steepness: "0.70"` (choose your fit)

![tanh_plot](https://github.com/nliaudat/floor-heating-controller/assets/6782613/958d41f8-109e-4d02-ace8-0586fbd23a2d)


