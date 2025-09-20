# Copyright (C) 2025 AndroidIDE-Rv2
# This file is part of AndroidIDE-Rv2 tools.
# Licensed under GNU General Public License v3 or later.

# We have two variants of our motd message loaded by login script:
#   1. motd.sh: A dynamic motd executed with bash and echos a
#      motd message with escape sequences, optionally with a terminal logo.
#   2. motd: A static motd just read as-is with cat and displayed.

sysconf_DATA = motd.sh motd
CLEANFILES = motd.sh motd

do_subst = sed -e "s%[@]TERMUX_PREFIX[@]%$(termux_prefix)%g"

define process-rule
$1: $1.in Makefile
	@echo "Creating $1"
	@$$(do_subst) < $(srcdir)/$1.in > $1
endef

$(eval $(call process-rule,motd.sh))

motd:
	@echo "Creating motd file"

	# ARv2 banner
	@echo "    _    ____        ____  " > motd
	@echo "   / \  |  _ \__   _|___ \ " >> motd
	@echo "  / _ \ | |_) \ \ / / __) |" >> motd
	@echo " / ___ \|  _ < \ V / / __/ " >> motd
	@echo "/_/   \_\_| \_\ \_/ |_____|" >> motd
	@echo "" >> motd

	@echo "Welcome to AndroidIDE-Rv2 Terminal!" >> motd
	@echo "" >> motd
	@echo "Community:  https://t.me/rv2ide" >> motd
	@echo "" >> motd

	@echo "Setup AndroidIDE-Rv2:" >> motd
	@echo " - Setup IDE: idesetup -c" >> motd
	@echo "" >> motd

	@echo "Working with packages:" >> motd
	@echo " - Search:  pkg search <query>" >> motd
	@echo " - Install: pkg install <package>" >> motd
	@echo " - Upgrade: pkg upgrade" >> motd
	@echo "" >> motd

	@echo "Report issues at https://github.com/AndroidIDE-Rv2Official/AndroidIDE-Rv2/issues" >> motd
