## Port mapping
The vhdl structure we retrieved was kinda tricky about port mapping.

In this table, we try to explain how everything
is mapped.

| Input Fifo  | Output Fifo  | nnlayer  | fsm  | neuron  |
|---|---|---|---|---|
| fifo_out_data  |   | data_in / write_data  |   |  data_in / write data |
| fifo_out_ack  |   | data_in_ready  | ctrl_we_valid  | ctrl_we_valid  |
| fifo_out_rdy  |   | data_in_valid  | sensor_we_valid  |   |
|   |   | write_mode  | fsm_mode  |   |
|   | fifo_in_data  | data_out  |   | sh_data_out (of first neuron)  |
|   | fifo_in_ack  | data_out_valid  |  out_fifo_in_ack |   |
|   | fifo_in_cnt  | out_fifo_room  | out_fifo_in_cnt  |   |
|   |   | end_of_frame  |   |   |