# Founders featured in Zane's Morning Brief

Never repeat anyone listed here. Alternate well-known and lesser-known figures.

**Read this first.** Each daily run starts from the initial commit on its own `claude/happy-hypatia-*` branch, so this file is NOT visible to the next run unless it sweeps every branch. Before picking a founder:

    git fetch -q origin '+refs/heads/*:refs/remotes/origin/*'
    for b in $(git for-each-ref --sort=-committerdate --format='%(refname:short)' refs/remotes/origin | head -5); do
      git ls-tree -r --name-only $b | grep -i founder | while read f; do git show $b:$f; done
    done

Skipping that sweep is why Masaru Ibuka ran on Dec 9, 11, 17 and 18, An Wang on Dec 16, and Madam C.J. Walker on Dec 15.

## Recent

| Date | Founder | Company | Profile |
|---|---|---|---|
| 2026-12-20 | Garrett Morgan | G.A. Morgan Hair Refining Co., National Safety Device Co., Cleveland Call | Lesser-known |
| 2026-12-19 | Morris Chang | TSMC | Well-known |
| 2026-12-18 | Masaru Ibuka (repeat) | Sony | Lesser-known |

## Full do-not-repeat list (consolidated from all branches, 2026-12-20)

Gary Kildall · Dame Stephanie "Steve" Shirley · Sara Blakely · Chuck Feeney · Rose Blumkin · Momofuku Ando · Lynn Conway · An Wang · Chester Carlson · Madam C.J. Walker · Bette Nesmith Graham · Isaiah Taylor · Whitney Wolfe Herd · Clément Delangue / Julien Chaumond / Thomas Wolf (Hugging Face) · Ruth Handler · Brian Chesky · Federico Faggin · Ida Rosenthal · Margaret Rudkin · Masaru Ibuka · Sakichi Toyoda · Soichiro Honda · Herb Kelleher · Josephine Cochrane · Anita Roddick · Ingvar Kamprad · Marion Donovan · Strive Masiyiwa · Konosuke Matsushita · N. R. Narayana Murthy · Tope Awotona · Wally Amos · Earl Bakken · Olive Ann Beech · John H. Johnson · Yvon Chouinard · Ole Kirk Christiansen · Sandra Kurtzig · Melanie Perkins · Annie Turnbo Malone · Estée Lauder · Fred Smith · Kiran Mazumdar-Shaw · Morris Chang · Garrett Morgan

## Unused candidates

Lesser-known: Arthur Rock, Ben Francis (Gymshark), King Camp Gillette, Maggie Lena Walker.
Well-known (next up, since Dec 20 was lesser-known): Mary Kay Ash, Akio Morita, Jensen Huang, Patrick & John Collison, Ratan Tata, Masayoshi Son, Reed Hastings.

## Standing rule (Zane, 2026-11-24)

Link every company or fund to its official site at first mention. If the site can't be confirmed, say so. Don't guess domains.
