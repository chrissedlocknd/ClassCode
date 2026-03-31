CC=             gcc
CFLAGS=         -std=gnu99 -g
TARGETS=        str_counts

all:            $(TARGETS)

#-------------------------------------------------------------------------------
# TODO: Add rule for str_counts
#-------------------------------------------------------------------------------

str_counts: str_counts.c
	$(CC) $(CFLAGS) -o $@ $<

#-------------------------------------------------------------------------------
# DO NOT MODIFY BELOW
#-------------------------------------------------------------------------------

test:
	        @$(MAKE) -sk test-all

test-all:	test-str

test-str:	str_counts
	@curl -sL https://yld.me/raw/df7e > str_counts.test.sh
	@chmod +x str_counts.test.sh
	@./str_counts.test.sh

clean:
	rm -f $(TARGETS)

.SUFFIXES:
