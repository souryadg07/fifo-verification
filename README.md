# FIFO Verification

A layered, class-based SystemVerilog verification environment for a parameterised synchronous FIFO, built without UVM: driver, monitor and scoreboard as independent components connected by mailboxes, with test classes, bug injection to prove the scoreboard catches faults, and four testbench versions that show the environment growing step by step.

The project is in [01_fifo_verification/](01_fifo_verification/): its README covers the DUT, testplan, coverage, bugs found and regression results. Shared simulation scripts are in [common/scripts/](common/scripts/).
