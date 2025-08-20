A) Daily push workflow (use every time)
# 1) Go to your repo
cd ~/projects/homelab-almanac

# 2) See what changed (optional)
git status

# 3) Stage everything (adds new/edited/deleted files)
git add -A

# 4) Commit with a clear message
git commit -m "docs(opnsense): add WAN/LAN setup notes and screenshots"

# 5) Push to GitHub
git push

Examples of good commit messages you can paste:
git commit -m "docs(proxmox): BIOS settings + install steps"
git commit -m "feat(vlans): add vlan10/20 plan + switch notes"
git commit -m "fix(docker): correct compose port mapping for pihole"

B) Jump to a section (plain cd commands)
cd ~/projects/homelab-almanac/01-proxmox-setup
cd ~/projects/homelab-almanac/02-opnsense-firewall
cd ~/projects/homelab-almanac/03-networking-vlans
cd ~/projects/homelab-almanac/04-linux-basics
cd ~/projects/homelab-almanac/05-containers-docker
cd ~/projects/homelab-almanac/06-services
cd ~/projects/homelab-almanac/07-automation
cd ~/projects/homelab-almanac/08-security-hardening

If the section folder doesn’t have a README yet, seed it:
cp ~/projects/homelab-almanac/templates/SECTION_README.md README.md

C) Helpful one-liners (add once, then reuse forever)
Paste these into KDE Terminal to add two helpers to your Bash profile:
# Add push helper and section navigator
echo 'gpush() { git add -A && git commit -m "${*:-chore: routine update}" && git push; }' >> ~/.bashrc
echo 'gsec()  { cd ~/projects/homelab-almanac/"$1" || echo "Section not found"; pwd; }' >> ~/.bashrc
echo 'mksec() { mkdir -p "$1"/{config,logs,tests} && cp ~/projects/homelab-almanac/templates/SECTION_README.md "$1"/README.md && echo "Created $1"; }' >> ~/.bashrc
source ~/.bashrc
Use them like this:
# quick push with a message
cd ~/projects/homelab-almanac
gpush "docs(proxmox): add storage + ISO upload notes"

# jump to a section
gsec 02-opnsense-firewall
# or with full name
gsec "05-containers-docker"

# create a new section skeleton anytime
cd ~/projects/homelab-almanac
mksec 06-services/pihole

D) Common tasks you’ll do a lot

Add a screenshot to your docs
# move image into media and reference it in README
mkdir -p ~/projects/homelab-almanac/media/opnsense
mv ~/Downloads/wan-config.png ~/projects/homelab-almanac/media/opnsense/

# inside 02-opnsense-firewall/README.md use:
# ![WAN config](../media/opnsense/wan-config.png)

# push
cd ~/projects/homelab-almanac
gpush "docs(opnsense): add WAN config screenshot"

Tag a milestone
cd ~/projects/homelab-almanac
git tag -a v0.1-proxmox-installed -m "Proxmox base install complete"
git push origin v0.1-proxmox-installed

Pull latest (if you updated on another machine)
cd ~/projects/homelab-almanac
git pull

E) Quick sanity checks (use anytime)
cd ~/projects/homelab-almanac
git status
git log --oneline -n 5
git remote -v

That’s it. Use plain cd to enter a section, work, then run the push block (or gpush "message").
