# MC6800 Instruction Set Reference

An independent technical reference for the Motorola MC6800 and MC6802 microprocessors.

This project provides an organized and accessible reference to the instruction set, including instruction syntax, addressing modes, opcodes, execution cycles, condition code flags, symbolic operations, and descriptions.

Its main focus is consistency, clarity, and educational usability, with particular attention to the symbolic representation of instruction operations.

Designed for desktop and mobile devices.

**Live application:** https://rnt-code.github.io/MC6800-instruction-set/

## Project Background

The project began with the use of an existing online MC6800 instruction set reference while reading Bob Southern's *Programming the 6800 Microprocessor*.

As I worked through the book, I started writing symbolic operations alongside the instruction examples. Rather than simply following the notation used by the online reference, I gradually adopted expressions that I considered clearer, more consistent, and easier to understand.

This experience revealed the need for a structured and coherent symbolic notation, particularly for educational purposes. What began as a personal study aid eventually evolved into an independent instruction set reference application.

## Objectives

The main objectives of this project are:

- Establish a consistent and unambiguous symbolic notation for representing instruction operations.
- Improve the clarity and readability of instruction descriptions and symbolic expressions.
- Distinguish explicitly between data, memory addresses, and memory contents.
- Provide a structured and consistent presentation of the instruction set.
- Facilitate the study and teaching of the MC6800 and MC6802 instruction set.
- Offer an accessible technical reference for both desktop and mobile devices.

## Improvements over the Original Reference

The original online reference served as an important starting point for this project. The application builds upon that reference through an independent review and a different approach to presenting the instruction set.

The main improvements include:

- **Symbolic Notation:** A consistent notation system was developed to represent instruction operations more clearly and systematically.
- **Technical Consistency:** Instruction entries were reviewed to identify and address inconsistencies in technical information and presentation.
- **Information Organization:** Instruction data was reorganized to provide a more structured and uniform reference.
- **Terminology and Descriptions:** Terminology, syntax, and descriptions were reviewed to improve clarity and consistency.
- **User Experience:** Navigation, search, and responsive layout were introduced to make the reference easier to use on desktop and mobile devices.

The original reference is acknowledged as the starting point of this work. This project is an independent development and does not claim authorship of the original material.

## Symbolic Notation and Conventions

A consistent symbolic notation is used throughout the instruction set reference to describe the operations performed by each instruction.

The notation aims to make the relationship between operands, registers, memory addresses, and data explicit, avoiding ambiguous representations and improving readability.

The conventions include:

- **Data operands:** `data8` and `data16` identify 8-bit and 16-bit data values.
- **Address operands:** `addr8` and `addr16` identify 8-bit and 16-bit address values.
- **Memory references:** `M[$xxxx]` represents the contents of a memory location at the specified address.
- **Registers:** Register names are used consistently to identify the processor's internal registers.
- **Symbolic operations:** Expressions describe the operations performed by each instruction and the resulting changes to registers, memory, and condition code flags.

These conventions are applied systematically throughout the instruction set table.

## Instruction Set Reference

The instruction set table provides detailed information for each processor instruction, organized into the following fields:

- **MNEMO:** Instruction mnemonic.
- **SYNTAX:** Instruction syntax and operands.
- **MODE:** Addressing mode.
- **BYTES:** Instruction length in bytes.
- **CODE:** Machine opcode.
- **CYCLES:** Number of processor clock cycles required for execution.
- **Condition Code Flags:** Effect of the instruction on the processor's condition code register flags.
- **SYMBOLIC OPERATION:** Symbolic representation of the operation performed by the instruction.
- **DESCRIPTION:** Brief explanation of the instruction's behavior.

The table is designed to provide a unified view of instruction encoding, execution characteristics, and functional behavior.

## User Interface and Features

The application provides a responsive interface designed for convenient access to the instruction set reference.

Key features include:

- **Instruction Search:** Quickly locate instructions by mnemonic.
- **Instruction Table:** Browse the complete instruction set in a structured tabular format.
- **Technical Reference:** Access supplementary information about addressing modes, processor registers, condition code flags, and symbolic notation conventions.
- **Responsive Layout:** Adapted for desktop and mobile devices.
- **Display Modes:** Light and dark themes for different viewing preferences.
- **Print Support:** A print-friendly layout for producing paper references.

## Technologies

The application is built using standard web technologies:

- **HTML5:** Document structure and content.
- **CSS3:** Layout, responsive design, themes, and visual presentation.
- **JavaScript:** Interactive features, search functionality, and table navigation.
- **GitHub Pages:** Application hosting and deployment.

## Project Status

**Current Version:** 1.0

The application is published and available for use.

Version 1.0 represents the first complete release, providing the instruction set reference, symbolic notation conventions, search functionality, and responsive user interface.

Further improvements and refinements may be introduced as the project evolves.

## Acknowledgements and References

This project was developed using existing technical references and documentation on the Motorola 6800 microprocessor family.

The following sources provided valuable reference material:

- **Bob Southern:** *Programming the 6800 Microprocessor*.
- **8bit-era.cz:** Original online MC6800 instruction set reference, which served as the starting point for this project.
- **Motorola:** Technical documentation and processor manuals related to the MC6800 and MC6802.

The original online reference is acknowledged for its contribution as a starting point for this independent work.

## License

This project is released under the MIT License.

See the [LICENSE](LICENSE) file for details.

Technical information and reference material originating from third-party sources remain subject to their respective terms and rights.
