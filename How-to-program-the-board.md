# Launch Vivado :100: 

* `cd Neurons/nn-zybo-for-students/`
* `source ${HOME}/settings/settings_vivado_2015_2.sh`
* `make vivado` to launch vivado

# Inside the beast

* click on "Run Synthesis" to generate the netlist
* click on "Run Implementation" to place and route
* click on "Generate Bitstream" to generate the programming file

# Launch the SDK

* click on "File" -> "Export" -> "Export Hardware"
* check the box "Include bitstream"
* click on "File" -> "Launch SDK" to launch the SDK :shipit: and click "OK"
* `hw_server -s tcp::3121` in a new terminal to launch the hardware server
