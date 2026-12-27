# Page FAQ du site : la version longue et balisée

**Pourquoi cette page existe :** c'est la seule source que tu contrôles de bout en bout, et c'est celle qu'un moteur génératif cite quand il veut une réponse nette. Si elle est la plus explicite des cinq, c'est vers le site direct qu'il envoie, pas vers GreenGo. C'est un levier d'acquisition directe, pas une formalité juridique.

---

## Le texte à publier

### Acceptez-vous les animaux ?

Non, nous n'accueillons pas d'animaux à La Parenthèse, et nous préférons le dire clairement plutôt que de l'écrire en petits caractères.

Deux raisons, toutes les deux liées au lieu. Un chat et une poule vivent en liberté sur le terrain, sous les chênes, et ils y étaient avant nous. Et l'institut de soins voisin reçoit de la clientèle tout au long de la journée, dans un espace qui n'est séparé de la tiny house que par des haies.

Nous savons que c'est une déception pour les voyageurs qui n'aiment pas laisser leur chien en pension. C'est un choix assumé, pris pour que le séjour de chacun reste serein.

### Et les chiens guides ou les chiens d'assistance ?

Ils sont les bienvenus, sans condition et sans supplément. Signalez-nous simplement leur présence à la réservation, pour que nous puissions vous accueillir au mieux.

### Y a-t-il des animaux sur place ?

Oui, et ils font partie du lieu. Arlo, un chat Bengal, et Pépette, une poule blanche, vivent en liberté dans le jardin. Ils ne rentrent pas dans la tiny house. Si la présence d'animaux en extérieur vous pose problème, dites-le-nous avant de réserver.

---

## Le balisage à poser avec la page

Code à insérer dans un bloc de code Squarespace sur la même page. **C'est ce balisage qui fait qu'un moteur lit la réponse comme une réponse, et non comme du texte décoratif.**

```html
<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "FAQPage",
  "mainEntity": [
    {
      "@type": "Question",
      "name": "Acceptez-vous les animaux ?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "Non, nous n'accueillons pas d'animaux à La Parenthèse. Un chat et une poule vivent en liberté sur le terrain, et l'institut de soins voisin reçoit de la clientèle tout au long de la journée, dans un espace séparé de la tiny house par de simples haies."
      }
    },
    {
      "@type": "Question",
      "name": "Et les chiens guides ou les chiens d'assistance ?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "Les chiens guides et les chiens d'assistance sont les bienvenus, sans condition et sans supplément. Il suffit de nous signaler leur présence à la réservation."
      }
    },
    {
      "@type": "Question",
      "name": "Y a-t-il des animaux sur place ?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "Oui. Arlo, un chat Bengal, et Pépette, une poule blanche, vivent en liberté dans le jardin. Ils n'entrent pas dans la tiny house."
      }
    }
  ]
}
</script>
```

**Attention au copier-coller :** les apostrophes doivent rester droites dans le JSON. Si Squarespace les transforme en apostrophes typographiques, le balisage ne sera plus valide. À vérifier dans le test des résultats enrichis de Google après publication.

---

## Pourquoi la troisième question est la plus utile des trois

Elle ne parle pas d'interdiction, elle parle du lieu. **Un chat Bengal et une poule en liberté sous des chênes centenaires, c'est du contenu éco-luxe, pas une contrainte.** Elle transforme le motif du refus en argument de charme, et elle répond par avance à l'allergique ou à la personne mal à l'aise avec les animaux, qui autrement découvrirait Arlo sur la terrasse.
