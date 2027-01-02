# Run from the scripts folder. Output goes to ../sim
TEST ?= reg_base_test
SEED ?= 1
WORK := ../sim/work
ARGS := -lib $(WORK) tb_top -sv_seed $(SEED) +UVM_TESTNAME=$(TEST)

.PHONY: compile run gui clean

compile:
	test -d $(WORK) || vlib $(WORK)
	vlog -sv -timescale 1ns/1ps -work $(WORK) -f rtl.f -f tb.f

run: compile
	vsim -c $(ARGS) -l ../sim/$(TEST)_$(SEED).log -do "run -all; quit -f"

gui: compile
	vsim -gui -voptargs=+acc $(ARGS) -onfinish stop -do "add wave /tb_top/vif/*; run -all"

clean:
	rm -rf ../sim/* transcript vsim.wlf