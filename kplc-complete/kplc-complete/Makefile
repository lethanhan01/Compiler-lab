CFLAGS = -c -Wall
CC = gcc

OBJS = main.o parser.o scanner.o reader.o charcode.o token.o error.o symtab.o semantics.o debug.o instructions.o codegen.o

all: kplc kplrun

kplc: ${OBJS}
	${CC} ${OBJS} -o kplc

# The virtual machine lives in interpreter/ (it has its own instructions.c)
VM_SRCS = interpreter/main.c interpreter/VM_duongnn.c interpreter/instructions.c

kplrun: ${VM_SRCS} interpreter/vm_duongnn.h interpreter/instructions.h
	${CC} -Wall ${VM_SRCS} -o kplrun

.PHONY: all test clean

%.o: %.c
	${CC} ${CFLAGS} $<

# Compile every tests/*.kpl and compare with the expected code in tests/expected
test: kplc
	@for f in tests/*.kpl; do \
	  name=`basename $$f .kpl`; \
	  rm -f tests/$$name.out; \
	  ./kplc $$f tests/$$name.out > /dev/null; \
	  if cmp -s tests/$$name.out tests/expected/$$name; then echo "$$name: OK"; \
	  else echo "$$name: DIFFERENT"; fi; \
	done

clean:
	rm -f *.o *~ kplc kplrun kplc.exe kplrun.exe tests/*.out
