# Uniform Deterministic Asymptotics for the Perimeter Deficit of Planar Integer Hulls

**Patrick Royer · Dynagénèse · RS02-H3 v0.2 · 7 December 2026**

**Preprint for independent mathematical review.** The proof is a candidate. The French original is authoritative. Writing and translation were assisted by AI. Two AI reviews addressed v0.1. No independent human validation or priority claim is asserted.

[English PDF](H3-v0.2-EN.pdf) · [French PDF](H3-v0.2-FR.pdf) · [English LaTeX](H3-v0.2-EN.tex) · [LaTeX français](H3-v0.2-FR.tex) · [Citation](H3-v0.2.bib)

## The question

Does a single square lattice give the same leading perimeter deficit for every placement, even when the placement changes with scale?

Fix a planar convex body $K$ with $C^2$ boundary and strictly positive curvature $\kappa$. Let $P$ denote perimeter. With $L=U(\mathbb Z^2+\xi)$, write $\Delta_R=P(RK)-P(\operatorname{conv}(RK\cap L))$. The proposed limit as real $R$ tends to infinity is

$$
\sup_{U\in\mathrm{SO}(2),\,\xi\in\mathbb T^2}
\left|R^{1/3}\Delta_R-C_{\mathrm{void}}\int_{\partial K}\kappa^{4/3}\,ds\right|\longrightarrow 0.
$$

For each scale a single placement is used for every normal direction. The coefficient is defined by a void probability on affine lattices. Sections 1–7 give the argument for the leading term. Sections 8–12 identify the same coefficient using a periodic parabolic chain. Only this comparison uses positive multiples of four for $R$.

No rate, second term, edgewise correspondence, certified decimal value or conclusion about the Riemann hypothesis is claimed.

## Invitation to review

We welcome a counterexample, a missing hypothesis, an earlier reference or a check of a single step. Please cite v0.2, the language, section and equation in a repository issue. Of particular interest are the passage to affine Haar measure (§§3–5), the uniform tail bound (§§6–7) and the primitive-vector normalization (§§9–12). Please omit confidential material from public issues.

## Version française

**Déficit de périmètre des enveloppes entières planes — Premier terme uniforme en rotation et en translation**

Prépublication proposée à l’examen de spécialistes. La version française fait foi. La rédaction et la traduction ont bénéficié d’une assistance par IA. Les deux contre-expertises par IA portaient sur la v0.1. La validation humaine indépendante de la v0.2 et l’antériorité restent à établir.

Pour un corps convexe plan fixé, à bord de classe $C^2$ et de courbure strictement positive, la preuve candidate propose la limite ci-dessus, uniforme en rotation et en translation du réseau carré. Le placement peut varier avec l’échelle et reste commun à toutes les normales à chaque échelle. Le théorème A porte sur les réels positifs. La comparaison parabolique du théorème B utilise une période pour les multiples positifs de quatre.

La comparaison concerne le premier terme. Aucun taux global, terme suivant, appariement des arêtes, chiffre décimal certifié ou résultat sur l’hypothèse de Riemann n’est revendiqué.

Pour signaler une lacune, un contre-exemple ou une référence antérieure, ouvrir une discussion dans les issues en indiquant la langue, la section et l’équation de la v0.2. Les avis partiels sont utiles. Ne pas publier de données confidentielles.

## Build · Compilation

Run XeLaTeX twice for each source from this directory. Compiler deux fois chaque source avec XeLaTeX depuis ce dossier. Latin Modern, fontspec, geometry, amsmath, amssymb, xcolor, fancyhdr and hyperref are required. References are embedded. Les références sont intégrées.

~~~sh
xelatex -interaction=nonstopmode -halt-on-error H3-v0.2-FR.tex
xelatex -interaction=nonstopmode -halt-on-error H3-v0.2-FR.tex
xelatex -interaction=nonstopmode -halt-on-error H3-v0.2-EN.tex
xelatex -interaction=nonstopmode -halt-on-error H3-v0.2-EN.tex
~~~

Check the distributed files against [SHA256SUMS.txt](SHA256SUMS.txt) before recompiling. Local builds may have different PDF metadata. Vérifier les fichiers distribués avant compilation. Les métadonnées des PDF recompilés peuvent différer.

## Citation and rights · Citation et droits

Royer, Patrick. *Uniform Deterministic Asymptotics for the Perimeter Deficit of Planar Integer Hulls*. Dynagénèse, RS02-H3, v0.2, 2026. Preprint. Use the version DOI from the Zenodo record once available. Utiliser le DOI de version indiqué sur la notice Zenodo dès sa disponibilité.

[License / Licence](LICENSE.md)
