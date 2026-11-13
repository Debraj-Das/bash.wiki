Usage: ff [options] [find args...]

Description:
  Fuzzy find files or directories using find + fzf.
  By default, searches directories and changes directory (cd) on selection.

Options:
  -d            Use pushd instead of cd when selecting a directory
  -f            Find files instead of directories; opens selection in nvim
  -i            Ignore hidden (dot) files and folders
  -h            Show this help

Defaults:
  - Type: directories (-type d)
  - Action: cd to selected directory
  - Hidden/dot entries: included
  - .git: always excluded
  - Search path: current directory (.) if none is given

Examples:
  ff                      # find dirs in ., cd on select
  ff -d                   # find dirs in ., pushd on select
  ff -i                   # find dirs, ignore dot entries
  ff -f                   # find files, open in nvim
  ff -f -i src            # find files in src, ignore dot entries
  ff -i -- -name '*.md'   # pass find predicates after --

```bash
ff() {
  local use_pushd=0
  local find_files=0
  local ignore_dot=0
  local -a find_args=()

  # Parse ff-specific options. Everything else is passed to find.
  while (( $# > 0 )); do
    case "$1" in
      -h)
        cat <<'EOF'
Usage: ff [options] [find args...]

Description:
  Fuzzy find files or directories using find + fzf.
  By default, searches directories and changes directory (cd) on selection.

Options:
  -d            Use pushd instead of cd when selecting a directory
  -f            Find files instead of directories; opens selection in nvim
  -i            Ignore hidden (dot) files and folders
  -h            Show this help

Defaults:
  - Type: directories (-type d)
  - Action: cd to selected directory
  - Hidden/dot entries: included
  - .git: always excluded
  - Search path: current directory (.) if none is given

Examples:
  ff                      # find dirs in ., cd on select
  ff -d                   # find dirs in ., pushd on select
  ff -i                   # find dirs, ignore dot entries
  ff -f                   # find files, open in nvim
  ff -f -i src            # find files in src, ignore dot entries
  ff -i -- -name '*.md'   # pass find predicates after --
EOF
        return 0
        ;;
      -d)
        use_pushd=1
        shift
        ;;
      -f)
        find_files=1
        shift
        ;;
      -i)
        ignore_dot=1
        shift
        ;;
      --)
        shift
        find_args+=("$@")
        break
        ;;
      *)
        find_args+=("$1")
        shift
        ;;
    esac
  done

  if (( ${#find_args[@]} == 0 )); then
    find_args=(.)
  fi

  # Always skip .git. Hidden entries are included by default.
  local -a prune_names=(-name .git)
  if (( ignore_dot )); then
    prune_names+=(-o -name '.?*')
  fi

  local selected
  if (( find_files )); then
    selected=$(find "${find_args[@]}" \( "${prune_names[@]}" \) -prune -o -type f -print 2>/dev/null | fzf --preview 'batcat --style=numbers --color=always --line-range :200 {} 2>/dev/null || ls -lah {}')
  else
    selected=$(find "${find_args[@]}" \( "${prune_names[@]}" \) -prune -o -type d -print 2>/dev/null | fzf --preview 'ls -lah {}')
  fi

  if [ -n "$selected" ]; then
    if (( find_files )); then
      nvim "$selected"
    elif (( use_pushd )); then
      pushd "$selected" >/dev/null || return
    else
      cd "$selected" || return
    fi
  fi
}
```