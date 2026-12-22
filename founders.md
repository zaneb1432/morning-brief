# Founder biographies already published

**Read this first.** Each daily run starts from the initial commit on its own `claude/happy-hypatia-*` branch, so this file is NOT visible to the next run unless it sweeps the other branches. Before picking a founder:

    git fetch -q origin '+refs/heads/claude/*:refs/remotes/origin/claude/*'
    for b in $(git for-each-ref --sort=-committerdate --format='%(refname:short)' refs/remotes/origin/claude | head -5); do
      git ls-tree -r --name-only $b | grep -i founder | while read f; do git show $b:$f; done
    done

Alternate between well-known and lesser-known figures.

## Recent

| Date | Founder | Company | Profile |
|---|---|---|---|
| 2026-12-22 | Mary Kay Ash | Mary Kay | Well-known |
| 2026-12-21 | Momofuku Ando | Nissin Foods | Lesser-known |
| 2026-12-20 | Garrett Morgan | G.A. Morgan Hair Refining Co., National Safety Device Co., Cleveland Call | Lesser-known |
| 2026-12-19 | Morris Chang | TSMC | Well-known |

## Full do-not-repeat list (consolidated from all branches, 2026-12-22)

Gary Kildall · Dame Stephanie "Steve" Shirley · Sara Blakely · Chuck Feeney · Rose Blumkin · Momofuku Ando · Lynn Conway · An Wang · Chester Carlson · Madam C.J. Walker · Bette Nesmith Graham · Isaiah Taylor · Whitney Wolfe Herd · Clément Delangue / Julien Chaumond / Thomas Wolf (Hugging Face) · Ruth Handler · Brian Chesky · Federico Faggin · Ida Rosenthal · Margaret Rudkin · Masaru Ibuka · Sakichi Toyoda · Soichiro Honda · Herb Kelleher · Josephine Cochrane · Anita Roddick · Ingvar Kamprad · Marion Donovan · Strive Masiyiwa · Konosuke Matsushita · N. R. Narayana Murthy · Tope Awotona · Wally Amos · Earl Bakken · Olive Ann Beech · John H. Johnson · Yvon Chouinard · Ole Kirk Christiansen · Sandra Kurtzig · Melanie Perkins · Annie Turnbo Malone · Estée Lauder · Fred Smith · Kiran Mazumdar-Shaw · Morris Chang · Garrett Morgan · Mary Kay Ash

## Unused candidates

Lesser-known (next up, since Dec 22 was well-known): Arthur Rock, King Camp Gillette, Maggie Lena Walker, Ben Francis (Gymshark).
Well-known: Akio Morita, Jensen Huang, Patrick & John Collison, Ratan Tata, Masayoshi Son, Reed Hastings.

## Standing rule (Zane, 2026-11-24)

Link every company or fund to its official site at first mention. If the site can't be confirmed, say so. Don't guess domains.
