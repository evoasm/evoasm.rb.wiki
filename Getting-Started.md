# Getting Started

## `evoasm-search`
The easiest way to get started is the `evoasm-search` command-line tool.

Put the following into a file, say `example.yml`

```yaml
instructions:
  # only instructions that
  # operate on xmm/ymm registers
  reg_types: [xmm]

  # regexp to filter by instruction name
  grep: (add|mul|sqrt).*?sd

# list of examples,
# here samples of sqrt(x**3 + 2 * x)
examples:
  0.0: 0.0
  0.5: 1.0606601717798212
  1.0: 1.7320508075688772
  1.5: 2.5248762345905194
  2.0: 3.4641016151377544
  2.5: 4.541475531146237
  3.0: 5.744562646538029
  3.5: 7.0622234459127675
  4.0: 8.48528137423857
  4.5: 10.00624804809475
  5.0: 11.61895003862225

# number of kernels
program_size: 1

# minimal (5) and maximal (15) length (instructions) of
# kernels to consider
kernel_size: 5..15

# size of population
population_size: 1600

# only programs with loss less
# than this are reported
# 0.0 is a perfect match
max_loss: 0.01

# parameters used during search
parameters: [reg0, reg1, reg2]

# restrict domain of parameters
# only allow 4 registers
domains:
  reg0: &regs [XMM0, XMM1, XMM2, XMM3]
  reg1: *regs
  reg2: *regs
```

Then run as follows:

    $ evoasm-search example.yml --log-level=1

On my machine, *Evoasm* will find a solution in less than a second:

```
Program 0, 21:57:57 (found after 0 seconds)
0x555556ceb620:  mulsd   xmm2, xmm1
0x555556ceb624:  vfmadd132sd   xmm3, xmm0, xmm2
0x555556ceb629:  vaddsd   xmm0, xmm1, xmm2
0x555556ceb62d:  vfnmadd132sd   xmm2, xmm1, xmm2
0x555556ceb632:  vaddsd   xmm1, xmm3, xmm1
0x555556ceb636:  vfmadd132sd   xmm0, xmm3, xmm1
0x555556ceb63b:  mulsd   xmm2, xmm2
0x555556ceb63f:  vsqrtsd   xmm2, xmm3, xmm2
0x555556ceb643:  vfmadd132sd   xmm0, xmm3, xmm3
0x555556ceb648:  sqrtsd   xmm1, xmm1
0x555556ceb64c:  vsqrtsd   xmm2, xmm2, xmm2
0x555556ceb650:  vfmadd231sd   xmm2, xmm3, xmm0

```

Once found a solution, *Evoasm* will start a [Pry](http://pryrepl.org/) session that
allows to further inspect the solution program:
```ruby
> fitness          # => 0.0
> program.run 1.0  # => [1.7320508075688772]
# test for values not in example list
> program.run 10.0 # => [31.937438845342623]
```

### Intron Elimination
The solutions found by *Evoasm* will contain nonfunctional code (so-called introns).

Introns can be removed using the `eliminate_introns!` method.

```ruby
> program.eliminate_introns!
> program.disassemble # => ["0x555556ceb620:  mulsd   xmm2, xmm1",
                      #     "0x555556ceb624:  vfmadd132sd   xmm3, xmm0, xmm2",
                      #     "0x555556ceb629:  vaddsd   xmm1, xmm3, xmm1",
                      #     "0x555556ceb62d:  sqrtsd   xmm1, xmm1"]
```

As you can see, this can considerably shorten the size of the solution.




## Using `Evoasm::Search` from Ruby

```ruby
def example
  x64 = Evoasm::X64.new
  insts = x64.instructions.select { |inst|  ... }
  
  search = Evoasm::Search.new x64,
              examples: {0.1: 0.2, 0.2: 0.4, ...},
              instructions: insts,
              program_size: (1..15),
              population_size: 1024,
              parameters: %i(reg0 reg1 reg2)

  search.start! do |program, fitness|
    puts "Found program #{program.disassemble} with fitness #{fitness}"

    # return false here to stop search
  end
end
```
