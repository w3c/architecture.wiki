# Index of W3C Registries

status: informal, not guaranteed to be complete

**registry** _noun_ : a place where official records are kept

## Normative Registries

### Registries contained within a W3C Recommendation

[Internationalization Tag Set](http://www.w3.org/TR/its20/) : [data categories](https://www.w3.org/TR/its20/#datacategory-description) - defines terms used by other technologies.

[XSD](https://www.w3.org/TR/xmlschema11-2/) : [Datatypes](https://www.w3.org/TR/xmlschema11-2/#built-in-datatypes) - defines built-in datatypes for the [XML Schema Definition Language](http://www.w3.org/TR/xmlschema11-2/).  Referenced normatively by several W3C Recommendations.

### Registries referenced from a W3C Recommendation

[DCMI Metadata Terms](http://dublincore.org/documents/2010/10/11/dcmi-terms/) - a vocabulary set defining a variety of terms.  [Referenced normatively](https://www.w3.org/TR/ldp/#bib-DC-TERMS) by [LDP](https://www.w3.org/TR/ldp/).  Maintained by the [Dublin Core Metadata Initiative](http://dublincore.org/).

[Microformats2](http://microformats.org/wiki/microformats2) - a vocabulary set from which [one item is referenced normatively](https://www.w3.org/TR/micropub/#bib-h-entry) by [Micropub](https://www.w3.org/TR/micropub/).  Maintained by the community.

[MSE Byte Stream Formats](https://www.w3.org/TR/mse-byte-stream-format-registry/) - a name registry [referenced ?normatively?](https://www.w3.org/TR/media-source/#byte-stream-format-specs) by [MSE](https://www.w3.org/TR/media-source/) mapping mime types to the specification describing each format.  Implemented as a Working Group Note with a public mail archive to propose additions.

[RDFa Core Initial Context](https://www.w3.org/2011/rdfa-context/rdfa-1.1) - predefined (namespace) prefixes, with values used in [HTML+RDFa](https://www.w3.org/TR/html-rdfa/).

[SSML 1.1](https://www.w3.org/TR/speech-synthesis11/) : [phoneme alphabet](https://www.w3.org/TR/speech-synthesis11/#edef_phoneme) - [pronunciation alphabet](https://www.w3.org/2001/10/synthesis) - a name registry with no documented maintenance policy.

[XPointer Registry](https://www.w3.org/2005/04/xpointer-schemes/) : [scheme names](https://www.w3.org/TR/xptr-framework/#scheme) - a name registry referenced normatively by [XLink](https://www.w3.org/TR/xlink11/) citing the specification defining each name with status _Registered_, _Pending_, _Rejected_.  The registry is maintained by the W3C Director.  Names may be submitted by the community.

### Registries contained within a W3C Recommendation-track document

[HTML 5.2](https://www.w3.org/TR/html52/) : [Link Types](https://www.w3.org/TR/html52/links.html#allowed-keywords-and-their-meanings) - a name registry, spec contains the definition.  Spec also cites [HTML5 link type extensions](http://microformats.org/wiki/existing-rel-values#HTML5_link_type_extensions); a community-maintained resource defining additional relations with status _proposed_ | _ratified_ | _discontinued_ as well as some "brainstorming".  Absolute URLs are also permitted explicitly (without registration).

[Permissions API](https://www.w3.org/TR/permissions/) : [Permission Registry](https://www.w3.org/TR/permissions/#permission-registry) - a name registry, spec cites the W3C (Rec-track) document providing the (normative) definition of each name.

Web Payments [Payment Method Identifiers](https://www.w3.org/TR/payment-method-id/) - defers to individual W3C payment method specifications (e.g. [Basic Card Payment](https://www.w3.org/TR/payment-method-basic-card/)) for simple strings.  Absolute URLs are also permitted explicitly (without registration).

### Registries referenced from a W3C Recommendation-track document

EME [Initialization Data Format](https://www.w3.org/TR/eme-initdata-registry/) - a name registry referenced informatively by [EME](https://www.w3.org/TR/encrypted-media/) citing the specification describing each name.  Implemented as a Working Group Note with a public mail archive to propose additions.

EME [Stream Format](https://www.w3.org/TR/eme-stream-registry/) - a name registry referenced informatively by [EME](https://www.w3.org/TR/encrypted-media/) citing the specification describing each name.  Implemented as a Working Group Note with a public mail archive to propose additions.

Web Payments [Card Network Identifiers](https://www.w3.org/Payments/card-network-ids) - enumerates short strings, no definition provided.  The registry is maintained by the Working Group.  Referenced ?normatively? by [Basic Card Payment supported networks](https://www.w3.org/TR/payment-method-basic-card/#dfn-supportednetworks).

## Registries in Incubation

[Web Budget API](https://wicg.github.io/budget-api/) : [OperationType](https://wicg.github.io/budget-api/#operation-type-enum) - a name registry, spec contains the definition, "[other] Specifications are encouraged to extend", no specific mechanism given.

[Feature Policy](https://wicg.github.io/feature-policy/) : [feature names](https://wicg.github.io/feature-policy/#feature-name) - non-normative reference to [Policy Controlled Features](https://github.com/WICG/feature-policy/blob/gh-pages/features.md); a community-maintained name registry providing the specification defining each name.  The TAG notes the maintenance question for this registry in issue [#75](https://github.com/WICG/feature-policy/issues/75).
