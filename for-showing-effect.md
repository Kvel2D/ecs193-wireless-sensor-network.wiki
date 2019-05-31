## How do I set receiver frequency between two nodes in tree_data.h
There are preset frequencies in tree_data.h, but if you want to use an undefined nodeID or change the present tree_data, here is an example.
`// 1`\s\s
`{`\s\s
`        .rx_frequency = NO_FREQ,`\s\s
`        .parent = 2,`\s\s
`        .has_sensor = true,`\s\s
`},`\s\s
// 2
{
        .rx_frequency = 433.50f,
        .parent = NO_ID,
        .has_sensor = false,
 },