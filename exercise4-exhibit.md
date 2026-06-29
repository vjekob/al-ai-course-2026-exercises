---
name: adding-number-series
description: How to add No. Series numbering to a Business Central table so its No. field is auto-assigned from a configured number series. Use when a table needs an auto-numbered No. field.
---

# Adding No. Series numbering to a table

This skill is the recipe for numbering a Business Central table the standard,
native way — the same way the base application numbers Customers, Items, and
Vendors.

It applies to any table that has a `Code[20]` primary key field named `"No."` and
a singleton setup table that holds configuration for the entity.

Throughout, replace `<Entity>` with the table name (e.g. `Author`) and `<Setup>`
with the setup table name (e.g. `Library Setup`).

## 1. Setup table — the default-series pointer

Add a single `Code[20]` field that names the default number series for the entity:

```al
field(<id>; "<Entity> Nos."; Code[20])
{
    Caption = '<Entity> Nos.';
records.';
    TableRelation = "No. Series";
}
```

- **Name** — `"<Entity> Nos."`, singular entity name with a trailing `"Nos."`,
  mirroring the base app (`"Customer Nos."`, `"Vendor Nos."`). Don't collapse it to
  `"<Entity> No."`.
- **Type** — `Code[20]`.
- **TableRelation** — `"No. Series"`. The lookup is the whole UX; this field needs
  **no triggers**.

Surface it on the setup card page under a dedicated group for number series:

```al
group("Number Series")
{
    Caption = 'Number Series';
    field("<Entity> Nos."; Rec."<Entity> Nos.")
    {
        ApplicationArea = All;
    }
}
```

## 2. Entity table — the "No. Series" storage field

The entity records which series produced its current `"No."`:

```al
field(<id>; "No. Series"; Code[20])
{
    Caption = 'No. Series';
';
    TableRelation = "No. Series";
    Editable = false;
}
```

Name it **literally** `"No. Series"` — don't abbreviate or rename. It is
`Editable = false` because the user never types into it; the triggers maintain it.
Surface it next to `"No."` on the entity's card page.

## 3. Entity table — OnInsert auto-assignment

When a record is inserted with a blank `"No."`, pull the next number from the
configured default series:

```al
trigger OnInsert()
var
    <Setup>: Record "<Setup>";
    NoSeries: Codeunit "No. Series";
begin
    if "No." = '' then begin
        <Setup>.Get();
        <Setup>.TestField("<Entity> Nos.");
        "No. Series" := <Setup>."<Entity> Nos.";
        "No." := NoSeries.GetNextNo("No. Series");
    end;
end;
```

If `"No."` is already filled (the user typed it, or AssistEdit set it), do nothing.

## 4. Entity table — OnValidate of the "No." field

When the user types a number that differs from the previous value, confirm the
series permits manual numbers, and clear `"No. Series"` (a manually typed number
came from no series):

```al
field(<id>; "No."; Code[20])
{
    Caption = 'No.';
    trigger OnValidate()
    var
        <Setup>: Record "<Setup>";
        NoSeries: Codeunit "No. Series";
    begin
        if "No." <> xRec."No." then begin
            <Setup>.Get();
            NoSeries.TestManual(<Setup>."<Entity> Nos.");
            "No. Series" := '';
        end;
    end;
}
```

## 5. Entity table — the AssistEdit procedure

A public procedure the card calls when the user clicks the assist-edit button on
`"No."`. It lets the user pick a related series and assigns the next number from it:

```al
procedure AssistEdit(Old<Entity>: Record "<Entity>"): Boolean
var
    <Setup>: Record "<Setup>";
    NoSeries: Codeunit "No. Series";
begin
    <Setup>.Get();
    <Setup>.TestField("<Entity> Nos.");
    if NoSeries.LookupRelatedNoSeries(<Setup>."<Entity> Nos.", Old<Entity>."No. Series", "No. Series") then begin
        "No." := NoSeries.GetNextNo("No. Series");
        exit(true);
    end;
end;
```

It returns `true` when it assigned a number, `false` when the user cancelled — the
card uses that to decide whether to refresh.

## 6. Card page — the AssistEdit trigger

Enable assist-edit on the `"No."` field and forward to the table's procedure:

```al
field("No."; Rec."No.")
{
    ApplicationArea = All;
    AssistEdit = true;
    trigger OnAssistEdit()
    begin
        if Rec.AssistEdit(xRec) then
            CurrPage.Update();
    end;
}
```

This is the base-app convention: `Rec.AssistEdit(xRec)` is the published call site,
and `CurrPage.Update()` runs only when a new number was assigned.
