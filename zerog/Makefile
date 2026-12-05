CXX ?= g++
CXXFLAGS_COMMON = -std=c++17 -Wall -Wextra -Iinclude -Itests
SRC = tests/run_all.cpp tests/test_features.cpp tests/test_world.cpp tests/test_orbit.cpp tests/test_input.cpp tests/test_dsp.cpp tests/test_texture.cpp tests/test_charrack.cpp tests/test_tubeaa.cpp tests/test_engine.cpp

all: out/zerog_tests

out/zerog_tests: $(SRC) $(wildcard include/zerog/*.h) $(wildcard tests/*.h)
	@mkdir -p out
	$(CXX) $(CXXFLAGS_COMMON) -O2 -DNDEBUG $(SRC) -pthread -o $@

out/zerog_tests_san: $(SRC) $(wildcard include/zerog/*.h) $(wildcard tests/*.h)
	@mkdir -p out
	$(CXX) $(CXXFLAGS_COMMON) -O1 -g -fsanitize=address,undefined -fno-sanitize-recover=undefined $(SRC) -pthread -o $@

out/bench: tests/bench.cpp $(wildcard include/zerog/*.h)
	@mkdir -p out
	$(CXX) $(CXXFLAGS_COMMON) -O2 -DNDEBUG tests/bench.cpp -o $@

test: out/zerog_tests
	./out/zerog_tests out/results.csv

test-san: out/zerog_tests_san
	./out/zerog_tests_san out/results_san.csv

bench: out/bench
	./out/bench

.PHONY: all test test-san bench

out/bench_texture: tests/bench_texture.cpp include/zerog/texture.h
	@mkdir -p out
	$(CXX) $(CXXFLAGS_COMMON) -O2 -DNDEBUG tests/bench_texture.cpp -o $@

bench-texture: out/bench_texture
	./out/bench_texture

.PHONY: bench-texture
