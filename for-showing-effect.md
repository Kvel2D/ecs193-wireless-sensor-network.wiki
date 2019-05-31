## How do I set receiver frequency between two nodes in tree_data.h
There are preset frequencies in tree_data.h, but if you want to use an undefined nodeID or change the present tree_data, here is an example.
`// 1`<br>
`{`<br>
`        .rx_frequency = NO_FREQ,`<br>
`        .parent = 2,`<br>
`        .has_sensor = true,`<br>
`},`<br>
// 2<br>
{<br>
        .rx_frequency = 433.50f,<br>
        .parent = NO_ID,<br>
        .has_sensor = false,<br>
 },<br>