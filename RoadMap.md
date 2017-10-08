This is the short term roadmap for the new .NET Core version of illNES.

Progress is being tracked and managed by issues and projects, but milestones are informed by this document.

Because this is short term it basically just roadmaps the CPU development for now. A complete CPU takes us beyond the C++ version anyway, so as that goal looms, we'll reconsider the roadmap for the rest of the project.

# CPU

- [x] BaseMemoryInterface
- [x] Addressing Modes
- [ ] Instruction set
  - [ ] Implied Mode
    - [x] NOP
    - [ ] BRK
    - [ ] SET flags
      - [ ] SEC
      - [ ] SED
      - [ ] SEI
    - [ ] CLEAR flags
      - [ ] CLC
      - [ ] CLD
      - [ ] CLI
      - [ ] CLV
    - [ ] Transfer Registers
      - [ ] TAX
      - [ ] TAY
      - [ ] TSX
      - [ ] TXA
      - [ ] TXS
      - [ ] TYA
    - [ ] Stack operations (Push and Pull)
      - [ ] PHA
      - [ ] PHP
      - [ ] PLA
      - [ ] PLP
  - [ ] Register / Memory operations
    - [ ] Store Registers
      - [ ] STA
      - [ ] STX
      - [ ] STY
    - [ ] Load Registers
      - [ ] LDA
      - [ ] LDX
      - [ ] LDY
    - [ ] Increment / Decrement
      - [ ] INC
      - [ ] INX
      - [ ] INY
      - [ ] DEC
      - [ ] DEX
      - [ ] DEY
    - [ ] Compare
      - [ ] CMP
      - [ ] CPX
      - [ ] CPY
  - [ ] Bitwise and Math operations
    - [ ] ADC
    - [ ] AND
    - [ ] ASL
    - [ ] BIT
    - [ ] EOR
    - [ ] LSR
    - [ ] ROL
    - [ ] ROR
    - [ ] SBC
  - [ ] Branches
    - [ ] BCC
    - [ ] BCS
    - [ ] BEQ
    - [ ] BMI
    - [ ] BNE
    - [ ] BPL
    - [ ] BVC
    - [ ] BVS
  - [ ] Jumps
    - [ ] JMP
    - [ ] JSR
    - [ ] Returns
      - [ ] RTI
      - [ ] RTS