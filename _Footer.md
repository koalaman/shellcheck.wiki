cmd <<< $var         # Requires quoting on Bash 3 (but not 4+)
: ${var=default}     # Should be quoted to avoid DoS when var='*/*/*/*/*/*'debug=""
[[ $1 == "--trace-commands" ]] && debug="yes"
bash ${debug:+"-x"} scriptdebug=""
[[ $1 == "--trace-commands" ]] && debug="-x"
bash $debug scriptmake_with_flags() {
  [ "$debug" = "yes" ] && set -- -d "$@"
  make -j 5 -B "$@"
}
make_with_flags fileoptions=(-j 5 -B) # ksh88: set -A options -- -j 5 -B
[[ $debug == "yes" ]] && options=("${options[@]}" -d)
make "${options[@]}" fil