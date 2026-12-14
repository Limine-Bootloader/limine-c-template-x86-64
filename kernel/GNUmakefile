# Nuke built-in rules.
.SUFFIXES:

# Delete the target of a failed recipe.
.DELETE_ON_ERROR:

# GNU make before 3.81 takes this for an undefined variable.
ifeq ($(or yes),)
    $(error GNU make 3.81 or later is required)
endif

# This is the name that our final executable will have.
# Change as needed.
override OUTPUT := kernel

# Install prefix; /usr/local is a good, standard default pick.
PREFIX := /usr/local

# User controllable toolchain and toolchain prefix.
TOOLCHAIN :=
TOOLCHAIN_PREFIX :=
ifneq ($(TOOLCHAIN),)
    ifeq ($(TOOLCHAIN_PREFIX),)
        TOOLCHAIN_PREFIX := $(TOOLCHAIN)-
    endif
endif

# User controllable C compiler command.
ifneq ($(TOOLCHAIN_PREFIX),)
    CC := $(TOOLCHAIN_PREFIX)gcc
else
    CC := cc
endif

# Defaults overrides for variables if using "llvm" as toolchain.
ifeq ($(TOOLCHAIN),llvm)
    CC := clang
endif

# User controllable C flags.
CFLAGS := -g -O2 -pipe

# User controllable C preprocessor flags. We set none by default.
CPPFLAGS :=

# User controllable nasm command and flags.
NASM := nasm
NASMFLAGS := -g

# User controllable linker flags. We set none by default.
LDFLAGS :=

# The goals to make: those given, as make itself records them, or else the
# default one.
override GOALS := $(if $(filter default,$(origin MAKECMDGOALS)),$(MAKECMDGOALS),all)

# The goals other than cleaning and uninstalling, which need neither the
# dependencies nor a toolchain.
override BUILD_GOALS := $(filter-out clean distclean uninstall,$(GOALS))

# Ensure the dependencies have been obtained, and set up the toolchain
# helper, which makes Clang target the architecture and link with LLD.
ifneq ($(BUILD_GOALS),)
    ifeq ($(wildcard .deps-obtained),)
        $(error Please run the ./get-deps script first)
    endif
    override TCH_ARCH := x86_64
    override TCH_TARGET_MACRO := __x86_64__
    override TCH_TARGET_FLAGS := -m64
    override TCH_CLANG_TARGET := x86_64-unknown-none-elf
    # Have the toolchain helper check nasm too.
    override TCH_TOOLS := NASM
    override TCH_CLANG_LD := lld
    override TCH_FORMAT := ELF
    # The oldest versions that the build and its dependencies work with.
    override TCH_MIN_GCC := 4.8
    override TCH_MIN_CLANG := 6
    override TCH_MIN_DRIVER_LD_LLD := 6
    override TCH_CROSS_HINT := use TOOLCHAIN=llvm or a cross compiler for x86_64 with TOOLCHAIN_PREFIX
    include gmake-toolchain-helper/init.mk
endif

# Internal C flags that should not be changed by the user.
override CFLAGS += \
    -Wall \
    -Wextra \
    -std=gnu11 \
    -ffreestanding \
    -fno-builtin \
    -fno-exceptions \
    -fno-asynchronous-unwind-tables \
    -fno-unwind-tables \
    -fno-common \
    -fno-strict-aliasing \
    -fno-stack-protector \
    -fno-stack-check \
    -fno-PIC \
    -ffunction-sections \
    -fdata-sections \
    -m64 \
    -march=x86-64 \
    -mno-80387 \
    -mno-mmx \
    -mno-sse \
    -mno-red-zone \
    -mcmodel=kernel

# Internal C preprocessor flags that should not be changed by the user.
override CPPFLAGS := \
    -nostdinc \
    -I src \
    -I limine-protocol/include \
    -isystem freestanding-c-hdrs/include \
    $(CPPFLAGS) \
    -MD \
    -MP

# Internal nasm flags that should not be changed by the user.
override NASMFLAGS := \
    -f elf64 \
    $(patsubst -g,-g -F dwarf,$(NASMFLAGS)) \
    -i src/ \
    -Wall

# Always ask for a build ID, naming its style, as compilers and linkers
# differ on both. Comes before LDFLAGS, which can override it.
override LDFLAGS := \
    -Wl,--build-id=sha1 \
    $(LDFLAGS)

# Internal linker flags that should not be changed by the user.
override LDFLAGS += \
    -nostdlib \
    -static \
    -Wl,-z,max-page-size=0x1000 \
    -Wl,-z,noexecstack \
    -Wl,--gc-sections \
    -Wl,-T,linker-scripts/x86_64.lds \
    -Wl,-m,elf_x86_64

# Check the toolchain, and add the flags that depend on it, for the goals that
# build something.
ifneq ($(BUILD_GOALS),)
    # Check the toolchain with the internal flags, which also makes Clang link
    # with LLD unless LDFLAGS picks another linker.
    include gmake-toolchain-helper/check.mk

    # Flags that depend on the toolchain.
    override CFLAGS += \
        $(call TCH_DRIVER_HAS_COMPILE_FLAG,CC,-fno-stack-clash-protection)
    override CFLAGS += \
        $(call TCH_DRIVER_HAS_COMPILE_FLAG,CC,-fcf-protection=none)

    # Some compilers link static PIEs even when asked for -static, so pass
    # them -no-pie when linking if they support it, and tell the linker as
    # well, as the compiler does not always pass this on.
    override LDFLAGS += \
        $(call TCH_DRIVER_HAS_LINK_FLAG,-no-pie)
    override LDFLAGS += \
        $(call TCH_LINKER_HAS_FLAG,-no-pie)

    # Check that the linker links correctly, now that the flags are final,
    # and follows linker scripts, as the build links with its own.
    override TCH_LINKER_SCRIPT := 1
    include gmake-toolchain-helper/link.mk
endif

# Use "find" to glob all *.c, *.S, and *.asm files in the tree and obtain the
# object and header dependency file names.
override SRCFILES := $(shell find -L src freestanding-lgrt/src -type f 2>/dev/null | LC_ALL=C sort)
override CFILES := $(filter %.c,$(SRCFILES))
override ASFILES := $(filter %.S,$(SRCFILES))
override NASMFILES := $(filter %.asm,$(SRCFILES))
override OBJ := $(addprefix obj/,$(CFILES:.c=.c.o) $(ASFILES:.S=.S.o) $(NASMFILES:.asm=.asm.o))
override HEADER_DEPS := $(addprefix obj/,$(CFILES:.c=.c.d) $(ASFILES:.S=.S.d) $(NASMFILES:.asm=.asm.d))

# Default target. This must come first, before header dependencies.
.PHONY: all
all: bin/$(OUTPUT)

# Include header dependencies.
-include $(HEADER_DEPS)

# Each kind of file depends on records of the variables it is built with,
# named after them, which the toolchain helper remakes when they change.
override TCH_RECORDS := $(addprefix obj/,CC CFLAGS CPPFLAGS LDFLAGS NASM NASMFLAGS OBJ)
ifneq ($(BUILD_GOALS),)
    include gmake-toolchain-helper/records.mk
endif

# Link rules for the final executable.
bin/$(OUTPUT): GNUmakefile obj/CC obj/CFLAGS obj/LDFLAGS obj/OBJ linker-scripts/x86_64.lds $(OBJ)
	mkdir -p "$(dir $@)"
	$(CC) $(CFLAGS) $(LDFLAGS) $(OBJ) -o $@

# The compiler may emit calls to the memory functions and the compiler
# runtime that LTO does not account for, so never build those with LTO.
obj/src/memory.c.o obj/freestanding-lgrt/src/freestanding-lgrt.c.o: override CFLAGS += -fno-lto

# Compilation rules for *.c files.
obj/%.c.o: %.c GNUmakefile obj/CC obj/CFLAGS obj/CPPFLAGS
	mkdir -p "$(dir $@)"
	$(CC) $(CFLAGS) $(CPPFLAGS) -c $< -o $@

# Compilation rules for *.S files.
obj/%.S.o: %.S GNUmakefile obj/CC obj/CFLAGS obj/CPPFLAGS
	mkdir -p "$(dir $@)"
	$(CC) $(CFLAGS) $(CPPFLAGS) -c $< -o $@

# Compilation rules for *.asm (nasm) files.
obj/%.asm.o: %.asm GNUmakefile obj/NASM obj/NASMFLAGS
	mkdir -p "$(dir $@)"
	$(NASM) $(NASMFLAGS) -MD $(@:.o=.d) -MP $< -o $@

# Remove object files and the final executable.
.PHONY: clean
clean:
	rm -rf bin obj

# Remove everything built and generated including downloaded dependencies.
.PHONY: distclean
distclean: clean
	rm -rf .deps-obtained .cache compile_commands.json freestanding-c-hdrs freestanding-lgrt gmake-toolchain-helper limine-protocol

# Install the final built executable to its final on-root location. Not
# install(1), which takes other arguments on illumos and Solaris.
.PHONY: install
install: all
	mkdir -p "$(DESTDIR)$(PREFIX)/share/$(OUTPUT)"
	cp bin/$(OUTPUT) "$(DESTDIR)$(PREFIX)/share/$(OUTPUT)/"
	chmod 644 "$(DESTDIR)$(PREFIX)/share/$(OUTPUT)/$(OUTPUT)"

# Try to undo whatever the "install" target did.
.PHONY: uninstall
uninstall:
	rm -f "$(DESTDIR)$(PREFIX)/share/$(OUTPUT)/$(OUTPUT)"
	rmdir "$(DESTDIR)$(PREFIX)/share/$(OUTPUT)" 2>/dev/null || :
