## How do I set receiver frequency between two nodes in tree_data.h
There are preset frequencies in tree_data.h, but if you want to use an undefined nodeID or change the present tree_data, here is an example.
`
// 1  
{  
        .rx_frequency = NO_FREQ,  
        .parent = 2,  
        .has_sensor = true,  
},  
// 2
{
        .rx_frequency = 433.50f,
        .parent = NO_ID,
        .has_sensor = false,
 },
`