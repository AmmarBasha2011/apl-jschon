# مكتبة jschon للغة APL

مكتبة jschon للغة APL. كلمات عربية للغة APL تلف حزمة Python الحقيقية `jschon`.

## التثبيت

```
عمار مكتبة تحميل jschon
```

أو من داخل مشروعك:

```apl
استورد jschon
```

## الاستخدام

المكتبة بتلف حزمة Python اسمها `jschon`، فلازم تكون متسطبة:

```
pip install jschon
```

## الكلمات اللي بتضيفها

**246 عنصراً عربياً** (الدوال: 233، الثوابت: 13).

| الكلمة | تقابل في Python | النوع |
|---|---|---|
| `جستشون_إنشاء_كاتالوج` | `jschon.create_catalog` | دالة |
| `جستشون_اوتبوت_إنشاء_اوتبوت` | `jschon.output.create_output` | دالة |
| `جستشون_اوتبوت_اوتبوت_فورماتير` | `jschon.output.output_formatter` | دالة |
| `جستشون_اوتبوت_باسيك` | `jschon.output.basic` | دالة |
| `جستشون_اوتبوت_ديتيليد` | `jschon.output.detailed` | دالة |
| `جستشون_اوتبوت_علم` | `jschon.output.flag` | دالة |
| `جستشون_اوتبوت_فيربوس` | `jschon.output.verbose` | دالة |
| `جستشون_اوتبوت_هيرارتشيكال` | `jschon.output.hierarchical` | دالة |
| `جستشون_جسون_JSON` | `jschon.json.JSON` | دالة |
| `جستشون_جسون_JSON_أدرج` | `jschon.json.JSON.insert` | دالة |
| `جستشون_جسون_JSON_أضف` | `jschon.json.JSON.add` | دالة |
| `جستشون_جسون_JSON_احذف` | `jschon.json.JSON.remove` | دالة |
| `جستشون_جسون_JSON_انسخ` | `jschon.json.JSON.copy` | دالة |
| `جستشون_جسون_JSON_تيست` | `jschon.json.JSON.test` | دالة |
| `جستشون_جسون_JSON_دومبس` | `jschon.json.JSON.dumps` | دالة |
| `جستشون_جسون_JSON_دومبف` | `jschon.json.JSON.dumpf` | دالة |
| `جستشون_جسون_JSON_ريبلاك` | `jschon.json.JSON.replace` | دالة |
| `جستشون_جسون_JSON_قيمة` | `jschon.json.JSON.value` | دالة |
| `جستشون_جسون_JSON_لودر` | `jschon.json.JSON.loadr` | دالة |
| `جستشون_جسون_JSON_لودس` | `jschon.json.JSON.loads` | دالة |
| `جستشون_جسون_JSON_لودف` | `jschon.json.JSON.loadf` | دالة |
| `جستشون_جسون_JSON_مسار` | `jschon.json.JSON.path` | دالة |
| `جستشون_جسون_JSON_موف` | `jschon.json.JSON.move` | دالة |
| `جستشون_جسونباتش_JSON_باتش` | `jschon.jsonpatch.JSONPatch` | دالة |
| `جستشون_جسونباتش_JSON_باتش_أدرج` | `jschon.jsonpatch.JSONPatch.insert` | دالة |
| `جستشون_جسونباتش_JSON_باتش_اسليست` | `jschon.jsonpatch.JSONPatch.aslist` | دالة |
| `جستشون_جسونباتش_JSON_باتش_وبيراتيون` | `jschon.jsonpatch.JSONPatchOperation` | دالة |
| `جستشون_جسونباتش_JSON_باتش_وبيراتيون_ابلي` | `jschon.jsonpatch.JSONPatchOperation.apply` | دالة |
| `جستشون_جسونباتش_JSON_باتش_وبيراتيون_اسديكت` | `jschon.jsonpatch.JSONPatchOperation.asdict` | دالة |
| `جستشون_جسونباتش_JSON_باتش_يفالوات` | `jschon.jsonpatch.JSONPatch.evaluate` | دالة |
| `جستشون_جسونباتش_أضف` | `jschon.jsonpatch.add` | دالة |
| `جستشون_جسونباتش_احذف` | `jschon.jsonpatch.remove` | دالة |
| `جستشون_جسونباتش_انسخ` | `jschon.jsonpatch.copy` | دالة |
| `جستشون_جسونباتش_باتش_وب` | `jschon.jsonpatch.PatchOp` | دالة |
| `جستشون_جسونباتش_تيست` | `jschon.jsonpatch.test` | دالة |
| `جستشون_جسونباتش_ريبلاك` | `jschon.jsonpatch.replace` | دالة |
| `جستشون_جسونباتش_موف` | `jschon.jsonpatch.move` | دالة |
| `جستشون_جسونباتش_نود` | `jschon.jsonpatch.Node` | دالة |
| `جستشون_جسونباتش_نود_نوع` | `jschon.jsonpatch.NodeType` | دالة |
| `جستشون_جسونبوينتير_JSON_بوينتير` | `jschon.jsonpointer.JSONPointer` | دالة |
| `جستشون_جسونبوينتير_JSON_بوينتير_بارس_وري_فراجمينت` | `jschon.jsonpointer.JSONPointer.parse_uri_fragment` | دالة |
| `جستشون_جسونبوينتير_JSON_بوينتير_وري_فراجمينت` | `jschon.jsonpointer.JSONPointer.uri_fragment` | دالة |
| `جستشون_جسونبوينتير_JSON_بوينتير_ونيسكاب` | `jschon.jsonpointer.JSONPointer.unescape` | دالة |
| `جستشون_جسونبوينتير_JSON_بوينتير_يسكاب` | `jschon.jsonpointer.JSONPointer.escape` | دالة |
| `جستشون_جسونبوينتير_JSON_بوينتير_يفالوات` | `jschon.jsonpointer.JSONPointer.evaluate` | دالة |
| `جستشون_جسونبوينتير_ريلاتيف_JSON_بوينتير` | `jschon.jsonpointer.RelativeJSONPointer` | دالة |
| `جستشون_جسونبوينتير_ريلاتيف_JSON_بوينتير_يفالوات` | `jschon.jsonpointer.RelativeJSONPointer.evaluate` | دالة |
| `جستشون_جسونستشيما_JSON_ستشيما` | `jschon.jsonschema.JSONSchema` | دالة |
| `جستشون_جسونستشيما_JSON_ستشيما_بارينتستشيما` | `jschon.jsonschema.JSONSchema.parentschema` | دالة |
| `جستشون_جسونستشيما_JSON_ستشيما_دوكومينت_روتستشيما` | `jschon.jsonschema.JSONSchema.document_rootschema` | دالة |
| `جستشون_جسونستشيما_JSON_ستشيما_ريساورك_روتستشيما` | `jschon.jsonschema.JSONSchema.resource_rootschema` | دالة |
| `جستشون_جسونستشيما_JSON_ستشيما_فاليدات` | `jschon.jsonschema.JSONSchema.validate` | دالة |
| `جستشون_جسونستشيما_JSON_ستشيما_ميتاستشيما` | `jschon.jsonschema.JSONSchema.metaschema` | دالة |
| `جستشون_جسونستشيما_JSON_ستشيما_يفالوات` | `jschon.jsonschema.JSONSchema.evaluate` | دالة |
| `جستشون_جسونستشيما_نتيجة` | `jschon.jsonschema.Result` | دالة |
| `جستشون_جسونستشيما_نتيجة_انوتات` | `jschon.jsonschema.Result.annotate` | دالة |
| `جستشون_جسونستشيما_نتيجة_اوتبوت` | `jschon.jsonschema.Result.output` | دالة |
| `جستشون_جسونستشيما_نتيجة_باس` | `jschon.jsonschema.Result.pass_` | دالة |
| `جستشون_جسونستشيما_نتيجة_تجاهل` | `jschon.jsonschema.Result.discard` | دالة |
| `جستشون_جسونستشيما_نتيجة_جلوبالس` | `jschon.jsonschema.Result.globals` | دالة |
| `جستشون_جسونستشيما_نتيجة_ريفستشيما` | `jschon.jsonschema.Result.refschema` | دالة |
| `جستشون_جسونستشيما_نتيجة_ستشيما_نود` | `jschon.jsonschema.Result.schema_node` | دالة |
| `جستشون_جسونستشيما_نتيجة_سيبلينج` | `jschon.jsonschema.Result.sibling` | دالة |
| `جستشون_جسونستشيما_نتيجة_فيل` | `jschon.jsonschema.Result.fail` | دالة |
| `جستشون_جسونستشيما_نتيجة_كوليكت_انوتاتيونس` | `jschon.jsonschema.Result.collect_annotations` | دالة |
| `جستشون_جسونستشيما_نتيجة_كوليكت_يرورس` | `jschon.jsonschema.Result.collect_errors` | دالة |
| `جستشون_جسونستشيما_نتيجة_نوسيرت` | `jschon.jsonschema.Result.noassert` | دالة |
| `جستشون_فورماتس_فاليدات_جسون_بوينتير` | `jschon.formats.validate_json_pointer` | دالة |
| `جستشون_فوكابولاري_ابليكاتور_أي_من_كيورد` | `jschon.vocabulary.applicator.AnyOfKeyword` | دالة |
| `جستشون_فوكابولاري_ابليكاتور_أي_من_كيورد_يفالوات` | `jschon.vocabulary.applicator.AnyOfKeyword.evaluate` | دالة |
| `جستشون_فوكابولاري_ابليكاتور_اديتيونال_بروبيرتيس_كيورد` | `jschon.vocabulary.applicator.AdditionalPropertiesKeyword` | دالة |
| `جستشون_فوكابولاري_ابليكاتور_اديتيونال_بروبيرتيس_كيورد_يفالوات` | `jschon.vocabulary.applicator.AdditionalPropertiesKeyword.evaluate` | دالة |
| `جستشون_فوكابولاري_ابليكاتور_باتيرن_بروبيرتيس_كيورد` | `jschon.vocabulary.applicator.PatternPropertiesKeyword` | دالة |
| `جستشون_فوكابولاري_ابليكاتور_باتيرن_بروبيرتيس_كيورد_يفالوات` | `jschon.vocabulary.applicator.PatternPropertiesKeyword.evaluate` | دالة |
| `جستشون_فوكابولاري_ابليكاتور_بروبيرتي_ناميس_كيورد` | `jschon.vocabulary.applicator.PropertyNamesKeyword` | دالة |
| `جستشون_فوكابولاري_ابليكاتور_بروبيرتي_ناميس_كيورد_يفالوات` | `jschon.vocabulary.applicator.PropertyNamesKeyword.evaluate` | دالة |
| `جستشون_فوكابولاري_ابليكاتور_بروبيرتيس_كيورد` | `jschon.vocabulary.applicator.PropertiesKeyword` | دالة |
| `جستشون_فوكابولاري_ابليكاتور_بروبيرتيس_كيورد_يفالوات` | `jschon.vocabulary.applicator.PropertiesKeyword.evaluate` | دالة |
| `جستشون_فوكابولاري_ابليكاتور_بريفيكس_عناصر_كيورد` | `jschon.vocabulary.applicator.PrefixItemsKeyword` | دالة |
| `جستشون_فوكابولاري_ابليكاتور_بريفيكس_عناصر_كيورد_يفالوات` | `jschon.vocabulary.applicator.PrefixItemsKeyword.evaluate` | دالة |
| `جستشون_فوكابولاري_ابليكاتور_ثين_كيورد` | `jschon.vocabulary.applicator.ThenKeyword` | دالة |
| `جستشون_فوكابولاري_ابليكاتور_ثين_كيورد_يفالوات` | `jschon.vocabulary.applicator.ThenKeyword.evaluate` | دالة |
| `جستشون_فوكابولاري_ابليكاتور_ديبيندينت_ستشيماس_كيورد` | `jschon.vocabulary.applicator.DependentSchemasKeyword` | دالة |
| `جستشون_فوكابولاري_ابليكاتور_ديبيندينت_ستشيماس_كيورد_يفالوات` | `jschon.vocabulary.applicator.DependentSchemasKeyword.evaluate` | دالة |
| `جستشون_فوكابولاري_ابليكاتور_عناصر_كيورد` | `jschon.vocabulary.applicator.ItemsKeyword` | دالة |
| `جستشون_فوكابولاري_ابليكاتور_عناصر_كيورد_يفالوات` | `jschon.vocabulary.applicator.ItemsKeyword.evaluate` | دالة |
| `جستشون_فوكابولاري_ابليكاتور_كل_من_كيورد` | `jschon.vocabulary.applicator.AllOfKeyword` | دالة |
| `جستشون_فوكابولاري_ابليكاتور_كل_من_كيورد_يفالوات` | `jschon.vocabulary.applicator.AllOfKeyword.evaluate` | دالة |
| `جستشون_فوكابولاري_ابليكاتور_نوت_كيورد` | `jschon.vocabulary.applicator.NotKeyword` | دالة |
| `جستشون_فوكابولاري_ابليكاتور_نوت_كيورد_يفالوات` | `jschon.vocabulary.applicator.NotKeyword.evaluate` | دالة |
| `جستشون_فوكابولاري_ابليكاتور_واحد_من_كيورد` | `jschon.vocabulary.applicator.OneOfKeyword` | دالة |
| `جستشون_فوكابولاري_ابليكاتور_واحد_من_كيورد_يفالوات` | `jschon.vocabulary.applicator.OneOfKeyword.evaluate` | دالة |
| `جستشون_فوكابولاري_ابليكاتور_ونيفالواتيد_بروبيرتيس_كيورد` | `jschon.vocabulary.applicator.UnevaluatedPropertiesKeyword` | دالة |
| `جستشون_فوكابولاري_ابليكاتور_ونيفالواتيد_بروبيرتيس_كيورد_يفالوات` | `jschon.vocabulary.applicator.UnevaluatedPropertiesKeyword.evaluate` | دالة |
| `جستشون_فوكابولاري_ابليكاتور_ونيفالواتيد_عناصر_كيورد` | `jschon.vocabulary.applicator.UnevaluatedItemsKeyword` | دالة |
| `جستشون_فوكابولاري_ابليكاتور_ونيفالواتيد_عناصر_كيورد_يفالوات` | `jschon.vocabulary.applicator.UnevaluatedItemsKeyword.evaluate` | دالة |
| `جستشون_فوكابولاري_ابليكاتور_يحتوي_كيورد` | `jschon.vocabulary.applicator.ContainsKeyword` | دالة |
| `جستشون_فوكابولاري_ابليكاتور_يحتوي_كيورد_يفالوات` | `jschon.vocabulary.applicator.ContainsKeyword.evaluate` | دالة |
| `جستشون_فوكابولاري_ابليكاتور_يف_كيورد` | `jschon.vocabulary.applicator.IfKeyword` | دالة |
| `جستشون_فوكابولاري_ابليكاتور_يف_كيورد_يفالوات` | `jschon.vocabulary.applicator.IfKeyword.evaluate` | دالة |
| `جستشون_فوكابولاري_ابليكاتور_يلس_كيورد` | `jschon.vocabulary.applicator.ElseKeyword` | دالة |
| `جستشون_فوكابولاري_ابليكاتور_يلس_كيورد_يفالوات` | `jschon.vocabulary.applicator.ElseKeyword.evaluate` | دالة |
| `جستشون_فوكابولاري_اري_من_سوبستشيماس` | `jschon.vocabulary.ArrayOfSubschemas` | دالة |
| `جستشون_فوكابولاري_اري_من_سوبستشيماس_جسونيفي` | `jschon.vocabulary.ArrayOfSubschemas.jsonify` | دالة |
| `جستشون_فوكابولاري_انوتاتيون_افتراضي_كيورد` | `jschon.vocabulary.annotation.DefaultKeyword` | دالة |
| `جستشون_فوكابولاري_انوتاتيون_اقرأ_فقط_كيورد` | `jschon.vocabulary.annotation.ReadOnlyKeyword` | دالة |
| `جستشون_فوكابولاري_انوتاتيون_اكتب_فقط_كيورد` | `jschon.vocabulary.annotation.WriteOnlyKeyword` | دالة |
| `جستشون_فوكابولاري_انوتاتيون_تيتل_كيورد` | `jschon.vocabulary.annotation.TitleKeyword` | دالة |
| `جستشون_فوكابولاري_انوتاتيون_ديبريكاتيد_كيورد` | `jschon.vocabulary.annotation.DeprecatedKeyword` | دالة |
| `جستشون_فوكابولاري_انوتاتيون_ديسكريبتيون_كيورد` | `jschon.vocabulary.annotation.DescriptionKeyword` | دالة |
| `جستشون_فوكابولاري_انوتاتيون_كونتينت_ستشيما_كيورد` | `jschon.vocabulary.annotation.ContentSchemaKeyword` | دالة |
| `جستشون_فوكابولاري_انوتاتيون_كونتينت_ستشيما_كيورد_يفالوات` | `jschon.vocabulary.annotation.ContentSchemaKeyword.evaluate` | دالة |
| `جستشون_فوكابولاري_انوتاتيون_كونتينت_ميديا_نوع_كيورد` | `jschon.vocabulary.annotation.ContentMediaTypeKeyword` | دالة |
| `جستشون_فوكابولاري_انوتاتيون_كونتينت_ينكودينج_كيورد` | `jschon.vocabulary.annotation.ContentEncodingKeyword` | دالة |
| `جستشون_فوكابولاري_انوتاتيون_يكسامبليس_كيورد` | `jschon.vocabulary.annotation.ExamplesKeyword` | دالة |
| `جستشون_فوكابولاري_سوبستشيما` | `jschon.vocabulary.Subschema` | دالة |
| `جستشون_فوكابولاري_سوبستشيما_جسونيفي` | `jschon.vocabulary.Subschema.jsonify` | دالة |
| `جستشون_فوكابولاري_سوبستشيما_ميكسين` | `jschon.vocabulary.SubschemaMixin` | دالة |
| `جستشون_فوكابولاري_سوبستشيما_ميكسين_جسونيفي` | `jschon.vocabulary.SubschemaMixin.jsonify` | دالة |
| `جستشون_فوكابولاري_فاليداتيون_أدنى_بروبيرتيس_كيورد` | `jschon.vocabulary.validation.MinPropertiesKeyword` | دالة |
| `جستشون_فوكابولاري_فاليداتيون_أدنى_بروبيرتيس_كيورد_يفالوات` | `jschon.vocabulary.validation.MinPropertiesKeyword.evaluate` | دالة |
| `جستشون_فوكابولاري_فاليداتيون_أدنى_طول_كيورد` | `jschon.vocabulary.validation.MinLengthKeyword` | دالة |
| `جستشون_فوكابولاري_فاليداتيون_أدنى_طول_كيورد_يفالوات` | `jschon.vocabulary.validation.MinLengthKeyword.evaluate` | دالة |
| `جستشون_فوكابولاري_فاليداتيون_أدنى_عناصر_كيورد` | `jschon.vocabulary.validation.MinItemsKeyword` | دالة |
| `جستشون_فوكابولاري_فاليداتيون_أدنى_عناصر_كيورد_يفالوات` | `jschon.vocabulary.validation.MinItemsKeyword.evaluate` | دالة |
| `جستشون_فوكابولاري_فاليداتيون_أدنى_يحتوي_كيورد` | `jschon.vocabulary.validation.MinContainsKeyword` | دالة |
| `جستشون_فوكابولاري_فاليداتيون_أدنى_يحتوي_كيورد_يفالوات` | `jschon.vocabulary.validation.MinContainsKeyword.evaluate` | دالة |
| `جستشون_فوكابولاري_فاليداتيون_أقصى_بروبيرتيس_كيورد` | `jschon.vocabulary.validation.MaxPropertiesKeyword` | دالة |
| `جستشون_فوكابولاري_فاليداتيون_أقصى_بروبيرتيس_كيورد_يفالوات` | `jschon.vocabulary.validation.MaxPropertiesKeyword.evaluate` | دالة |
| `جستشون_فوكابولاري_فاليداتيون_أقصى_طول_كيورد` | `jschon.vocabulary.validation.MaxLengthKeyword` | دالة |
| `جستشون_فوكابولاري_فاليداتيون_أقصى_طول_كيورد_يفالوات` | `jschon.vocabulary.validation.MaxLengthKeyword.evaluate` | دالة |
| `جستشون_فوكابولاري_فاليداتيون_أقصى_عناصر_كيورد` | `jschon.vocabulary.validation.MaxItemsKeyword` | دالة |
| `جستشون_فوكابولاري_فاليداتيون_أقصى_عناصر_كيورد_يفالوات` | `jschon.vocabulary.validation.MaxItemsKeyword.evaluate` | دالة |
| `جستشون_فوكابولاري_فاليداتيون_أقصى_يحتوي_كيورد` | `jschon.vocabulary.validation.MaxContainsKeyword` | دالة |
| `جستشون_فوكابولاري_فاليداتيون_أقصى_يحتوي_كيورد_يفالوات` | `jschon.vocabulary.validation.MaxContainsKeyword.evaluate` | دالة |
| `جستشون_فوكابولاري_فاليداتيون_باتيرن_كيورد` | `jschon.vocabulary.validation.PatternKeyword` | دالة |
| `جستشون_فوكابولاري_فاليداتيون_باتيرن_كيورد_يفالوات` | `jschon.vocabulary.validation.PatternKeyword.evaluate` | دالة |
| `جستشون_فوكابولاري_فاليداتيون_ديبيندينت_ريكويريد_كيورد` | `jschon.vocabulary.validation.DependentRequiredKeyword` | دالة |
| `جستشون_فوكابولاري_فاليداتيون_ديبيندينت_ريكويريد_كيورد_يفالوات` | `jschon.vocabulary.validation.DependentRequiredKeyword.evaluate` | دالة |
| `جستشون_فوكابولاري_فاليداتيون_ريكويريد_كيورد` | `jschon.vocabulary.validation.RequiredKeyword` | دالة |
| `جستشون_فوكابولاري_فاليداتيون_ريكويريد_كيورد_يفالوات` | `jschon.vocabulary.validation.RequiredKeyword.evaluate` | دالة |
| `جستشون_فوكابولاري_فاليداتيون_فريد_عناصر_كيورد` | `jschon.vocabulary.validation.UniqueItemsKeyword` | دالة |
| `جستشون_فوكابولاري_فاليداتيون_فريد_عناصر_كيورد_يفالوات` | `jschon.vocabulary.validation.UniqueItemsKeyword.evaluate` | دالة |
| `جستشون_فوكابولاري_فاليداتيون_كونست_كيورد` | `jschon.vocabulary.validation.ConstKeyword` | دالة |
| `جستشون_فوكابولاري_فاليداتيون_كونست_كيورد_يفالوات` | `jschon.vocabulary.validation.ConstKeyword.evaluate` | دالة |
| `جستشون_فوكابولاري_فاليداتيون_ماكسيموم_كيورد` | `jschon.vocabulary.validation.MaximumKeyword` | دالة |
| `جستشون_فوكابولاري_فاليداتيون_ماكسيموم_كيورد_يفالوات` | `jschon.vocabulary.validation.MaximumKeyword.evaluate` | دالة |
| `جستشون_فوكابولاري_فاليداتيون_مولتيبل_من_كيورد` | `jschon.vocabulary.validation.MultipleOfKeyword` | دالة |
| `جستشون_فوكابولاري_فاليداتيون_مولتيبل_من_كيورد_يفالوات` | `jschon.vocabulary.validation.MultipleOfKeyword.evaluate` | دالة |
| `جستشون_فوكابولاري_فاليداتيون_مينيموم_كيورد` | `jschon.vocabulary.validation.MinimumKeyword` | دالة |
| `جستشون_فوكابولاري_فاليداتيون_مينيموم_كيورد_يفالوات` | `jschon.vocabulary.validation.MinimumKeyword.evaluate` | دالة |
| `جستشون_فوكابولاري_فاليداتيون_نوع_كيورد` | `jschon.vocabulary.validation.TypeKeyword` | دالة |
| `جستشون_فوكابولاري_فاليداتيون_نوع_كيورد_يفالوات` | `jschon.vocabulary.validation.TypeKeyword.evaluate` | دالة |
| `جستشون_فوكابولاري_فاليداتيون_يكسكلوسيف_ماكسيموم_كيورد` | `jschon.vocabulary.validation.ExclusiveMaximumKeyword` | دالة |
| `جستشون_فوكابولاري_فاليداتيون_يكسكلوسيف_ماكسيموم_كيورد_يفالوات` | `jschon.vocabulary.validation.ExclusiveMaximumKeyword.evaluate` | دالة |
| `جستشون_فوكابولاري_فاليداتيون_يكسكلوسيف_مينيموم_كيورد` | `jschon.vocabulary.validation.ExclusiveMinimumKeyword` | دالة |
| `جستشون_فوكابولاري_فاليداتيون_يكسكلوسيف_مينيموم_كيورد_يفالوات` | `jschon.vocabulary.validation.ExclusiveMinimumKeyword.evaluate` | دالة |
| `جستشون_فوكابولاري_فاليداتيون_ينوم_كيورد` | `jschon.vocabulary.validation.EnumKeyword` | دالة |
| `جستشون_فوكابولاري_فاليداتيون_ينوم_كيورد_يفالوات` | `jschon.vocabulary.validation.EnumKeyword.evaluate` | دالة |
| `جستشون_فوكابولاري_فوتور_يد_كيورد_التالي` | `jschon.vocabulary.future.IdKeyword_Next` | دالة |
| `جستشون_فوكابولاري_فورمات_فورمات_فاليداتور` | `jschon.vocabulary.format.format_validator` | دالة |
| `جستشون_فوكابولاري_فورمات_فورمات_كيورد` | `jschon.vocabulary.format.FormatKeyword` | دالة |
| `جستشون_فوكابولاري_فورمات_فورمات_كيورد_يفالوات` | `jschon.vocabulary.format.FormatKeyword.evaluate` | دالة |
| `جستشون_فوكابولاري_فوكابولاري` | `jschon.vocabulary.Vocabulary` | دالة |
| `جستشون_فوكابولاري_كور_انتشور_كيورد` | `jschon.vocabulary.core.AnchorKeyword` | دالة |
| `جستشون_فوكابولاري_كور_ديفس_كيورد` | `jschon.vocabulary.core.DefsKeyword` | دالة |
| `جستشون_فوكابولاري_كور_ديناميك_انتشور_كيورد` | `jschon.vocabulary.core.DynamicAnchorKeyword` | دالة |
| `جستشون_فوكابولاري_كور_ديناميك_ريف_كيورد` | `jschon.vocabulary.core.DynamicRefKeyword` | دالة |
| `جستشون_فوكابولاري_كور_ديناميك_ريف_كيورد_ريسولف` | `jschon.vocabulary.core.DynamicRefKeyword.resolve` | دالة |
| `جستشون_فوكابولاري_كور_ديناميك_ريف_كيورد_يفالوات` | `jschon.vocabulary.core.DynamicRefKeyword.evaluate` | دالة |
| `جستشون_فوكابولاري_كور_ريف_كيورد` | `jschon.vocabulary.core.RefKeyword` | دالة |
| `جستشون_فوكابولاري_كور_ريف_كيورد_ريسولف` | `jschon.vocabulary.core.RefKeyword.resolve` | دالة |
| `جستشون_فوكابولاري_كور_ريف_كيورد_يفالوات` | `jschon.vocabulary.core.RefKeyword.evaluate` | دالة |
| `جستشون_فوكابولاري_كور_ستشيما_كيورد` | `jschon.vocabulary.core.SchemaKeyword` | دالة |
| `جستشون_فوكابولاري_كور_فوكابولاري_كيورد` | `jschon.vocabulary.core.VocabularyKeyword` | دالة |
| `جستشون_فوكابولاري_كور_كومينت_كيورد` | `jschon.vocabulary.core.CommentKeyword` | دالة |
| `جستشون_فوكابولاري_كور_يد_كيورد` | `jschon.vocabulary.core.IdKeyword` | دالة |
| `جستشون_فوكابولاري_كيورد` | `jschon.vocabulary.Keyword` | دالة |
| `جستشون_فوكابولاري_كيورد_يفالوات` | `jschon.vocabulary.Keyword.evaluate` | دالة |
| `جستشون_فوكابولاري_ليجاسي_اديتيونال_عناصر_كيورد_2019_09` | `jschon.vocabulary.legacy.AdditionalItemsKeyword_2019_09` | دالة |
| `جستشون_فوكابولاري_ليجاسي_اديتيونال_عناصر_كيورد_2019_09_يفالوات` | `jschon.vocabulary.legacy.AdditionalItemsKeyword_2019_09.evaluate` | دالة |
| `جستشون_فوكابولاري_ليجاسي_ريكورسيف_انتشور_كيورد_2019_09` | `jschon.vocabulary.legacy.RecursiveAnchorKeyword_2019_09` | دالة |
| `جستشون_فوكابولاري_ليجاسي_ريكورسيف_ريف_كيورد_2019_09` | `jschon.vocabulary.legacy.RecursiveRefKeyword_2019_09` | دالة |
| `جستشون_فوكابولاري_ليجاسي_ريكورسيف_ريف_كيورد_2019_09_ريسولف` | `jschon.vocabulary.legacy.RecursiveRefKeyword_2019_09.resolve` | دالة |
| `جستشون_فوكابولاري_ليجاسي_ريكورسيف_ريف_كيورد_2019_09_يفالوات` | `jschon.vocabulary.legacy.RecursiveRefKeyword_2019_09.evaluate` | دالة |
| `جستشون_فوكابولاري_ليجاسي_عناصر_كيورد_2019_09` | `jschon.vocabulary.legacy.ItemsKeyword_2019_09` | دالة |
| `جستشون_فوكابولاري_ليجاسي_عناصر_كيورد_2019_09_يفالوات` | `jschon.vocabulary.legacy.ItemsKeyword_2019_09.evaluate` | دالة |
| `جستشون_فوكابولاري_ليجاسي_ونيفالواتيد_عناصر_كيورد_2019_09` | `jschon.vocabulary.legacy.UnevaluatedItemsKeyword_2019_09` | دالة |
| `جستشون_فوكابولاري_ليجاسي_ونيفالواتيد_عناصر_كيورد_2019_09_يفالوات` | `jschon.vocabulary.legacy.UnevaluatedItemsKeyword_2019_09.evaluate` | دالة |
| `جستشون_فوكابولاري_ميتاستشيما` | `jschon.vocabulary.Metaschema` | دالة |
| `جستشون_فوكابولاري_ميتاستشيما_جلب_كوكلاس` | `jschon.vocabulary.Metaschema.get_kwclass` | دالة |
| `جستشون_فوكابولاري_وبجيكت_من_سوبستشيماس` | `jschon.vocabulary.ObjectOfSubschemas` | دالة |
| `جستشون_فوكابولاري_وبجيكت_من_سوبستشيماس_جسونيفي` | `jschon.vocabulary.ObjectOfSubschemas.jsonify` | دالة |
| `جستشون_كاتالوج_ريموت_ساورك` | `jschon.catalog.RemoteSource` | دالة |
| `جستشون_كاتالوج_ساورك` | `jschon.catalog.Source` | دالة |
| `جستشون_كاتالوج_كاتالوج` | `jschon.catalog.Catalog` | دالة |
| `جستشون_كاتالوج_كاتالوج_أضف_ستشيما` | `jschon.catalog.Catalog.add_schema` | دالة |
| `جستشون_كاتالوج_كاتالوج_أضف_وري_ساورك` | `jschon.catalog.Catalog.add_uri_source` | دالة |
| `جستشون_كاتالوج_كاتالوج_إنشاء_فوكابولاري` | `jschon.catalog.Catalog.create_vocabulary` | دالة |
| `جستشون_كاتالوج_كاتالوج_إنشاء_ميتاستشيما` | `jschon.catalog.Catalog.create_metaschema` | دالة |
| `جستشون_كاتالوج_كاتالوج_جلب_ستشيما` | `jschon.catalog.Catalog.get_schema` | دالة |
| `جستشون_كاتالوج_كاتالوج_جلب_فوكابولاري` | `jschon.catalog.Catalog.get_vocabulary` | دالة |
| `جستشون_كاتالوج_كاتالوج_جلب_كاتالوج` | `jschon.catalog.Catalog.get_catalog` | دالة |
| `جستشون_كاتالوج_كاتالوج_جلب_ميتاستشيما` | `jschon.catalog.Catalog.get_metaschema` | دالة |
| `جستشون_كاتالوج_كاتالوج_حمّل_جسون` | `jschon.catalog.Catalog.load_json` | دالة |
| `جستشون_كاتالوج_كاتالوج_ديل_ستشيما` | `jschon.catalog.Catalog.del_schema` | دالة |
| `جستشون_كاتالوج_كاتالوج_ذاكرة_مؤقتة` | `jschon.catalog.Catalog.cache` | دالة |
| `جستشون_كاتالوج_كاتالوج_هل_فورمات_ينابليد` | `jschon.catalog.Catalog.is_format_enabled` | دالة |
| `جستشون_كاتالوج_كاتالوج_ينابل_فورماتس` | `jschon.catalog.Catalog.enable_formats` | دالة |
| `جستشون_كاتالوج_لوكال_ساورك` | `jschon.catalog.LocalSource` | دالة |
| `جستشون_وتيلس_توبليفي` | `jschon.utils.tuplify` | دالة |
| `جستشون_وتيلس_جسون_دومبس` | `jschon.utils.json_dumps` | دالة |
| `جستشون_وتيلس_جسون_دومبف` | `jschon.utils.json_dumpf` | دالة |
| `جستشون_وتيلس_جسون_لودر` | `jschon.utils.json_loadr` | دالة |
| `جستشون_وتيلس_جسون_لودس` | `jschon.utils.json_loads` | دالة |
| `جستشون_وتيلس_جسون_لودف` | `jschon.utils.json_loadf` | دالة |
| `جستشون_وري_URI` | `jschon.uri.URI` | دالة |
| `جستشون_وري_URI_انسخ` | `jschon.uri.URI.copy` | دالة |
| `جستشون_وري_URI_ريسولف` | `jschon.uri.URI.resolve` | دالة |
| `جستشون_وري_URI_فاليدات` | `jschon.uri.URI.validate` | دالة |
| `جستشون_وري_URI_هل_ابسولوت` | `jschon.uri.URI.is_absolute` | دالة |
| `جستشون_وري_URI_يملك_ابسولوت_أساس` | `jschon.uri.URI.has_absolute_base` | دالة |
| `جستشون_يكسك_JSON_باتش_خطأ` | `jschon.exc.JSONPatchError` | دالة |
| `جستشون_يكسك_JSON_بوينتير_خطأ` | `jschon.exc.JSONPointerError` | دالة |
| `جستشون_يكسك_JSON_بوينتير_ريفيرينك_خطأ` | `jschon.exc.JSONPointerReferenceError` | دالة |
| `جستشون_يكسك_JSON_بوينتير_مالفورميد_خطأ` | `jschon.exc.JSONPointerMalformedError` | دالة |
| `جستشون_يكسك_JSON_خطأ` | `jschon.exc.JSONError` | دالة |
| `جستشون_يكسك_JSON_ستشيما_خطأ` | `jschon.exc.JSONSchemaError` | دالة |
| `جستشون_يكسك_URI_خطأ` | `jschon.exc.URIError` | دالة |
| `جستشون_يكسك_جستشون_خطأ` | `jschon.exc.JschonError` | دالة |
| `جستشون_يكسك_ريلاتيف_JSON_بوينتير_ريفيرينك_خطأ` | `jschon.exc.RelativeJSONPointerReferenceError` | دالة |
| `جستشون_يكسك_ريلاتيف_JSON_بوينتير_مالفورميد_خطأ` | `jschon.exc.RelativeJSONPointerMalformedError` | دالة |
| `جستشون_يكسك_كاتالوج_خطأ` | `jschon.exc.CatalogError` | دالة |
| `جستشون_جسونباتش_باتش_وب_ADD` | `jschon.jsonpatch.PatchOp.ADD` | ثابت |
| `جستشون_جسونباتش_باتش_وب_COPY` | `jschon.jsonpatch.PatchOp.COPY` | ثابت |
| `جستشون_جسونباتش_باتش_وب_MOVE` | `jschon.jsonpatch.PatchOp.MOVE` | ثابت |
| `جستشون_جسونباتش_باتش_وب_TEST` | `jschon.jsonpatch.PatchOp.TEST` | ثابت |
| `جستشون_جسونباتش_باتش_وب_احذف` | `jschon.jsonpatch.PatchOp.REMOVE` | ثابت |
| `جستشون_جسونباتش_باتش_وب_ريبلاك` | `jschon.jsonpatch.PatchOp.REPLACE` | ثابت |
| `جستشون_جسونبوينتير_JSON_INDEX_MANIP_RE` | `jschon.jsonpointer.JSON_INDEX_MANIP_RE` | ثابت |
| `جستشون_جسونبوينتير_JSON_INDEX_RE` | `jschon.jsonpointer.JSON_INDEX_RE` | ثابت |
| `جستشون_جسونبوينتير_JSON_بوينتير_RE` | `jschon.jsonpointer.JSON_POINTER_RE` | ثابت |
| `جستشون_جسونبوينتير_TYPE_تشيكينج` | `jschon.jsonpointer.TYPE_CHECKING` | ثابت |
| `جستشون_جسونبوينتير_ريلاتيف_JSON_بوينتير_RE` | `jschon.jsonpointer.RELATIVE_JSON_POINTER_RE` | ثابت |
| `جستشون_جسونستشيما_TYPE_تشيكينج` | `jschon.jsonschema.TYPE_CHECKING` | ثابت |
| `جستشون_فوكابولاري_TYPE_تشيكينج` | `jschon.vocabulary.TYPE_CHECKING` | ثابت |
