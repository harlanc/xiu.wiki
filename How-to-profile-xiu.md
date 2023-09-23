We can use [flamegraph](https://github.com/flamegraph-rs/flamegraph) to profile xiu binary, use the following command to generate svg file:

    sudo flamegraph -o my_flamegraph.svg -- ./xiu -w

And then open the svg file in browser to see the flame graph.