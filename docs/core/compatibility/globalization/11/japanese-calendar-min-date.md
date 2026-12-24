---
title: "Breaking change: Japanese Calendar minimum supported date corrected"
description: "Learn about the breaking change in .NET 11 where the Japanese Calendar minimum supported date was corrected from 1868-09-08 to 1868-10-23."
ms.date: 11/10/2026
ai-usage: ai-assisted
---

# Japanese Calendar minimum supported date corrected

The start date of the Japanese Meiji era has been updated from `1868-09-08` to `1868-10-23` to reflect the latest Unicode Common Locale Data Repository (CLDR) data and improved historical accuracy. This date also serves as the minimum supported date in the Japanese calendar.

## Version introduced

.NET 11

## Previous behavior

Previously, <xref:System.Globalization.JapaneseCalendar.MinSupportedDateTime?displayProperty=nameWithType> returned `1868-09-08`. <xref:System.Globalization.JapaneseCalendar> accepted dates between `1868-09-08` and `1868-10-23` as valid.

## New behavior

Starting in .NET 11, <xref:System.Globalization.JapaneseCalendar.MinSupportedDateTime?displayProperty=nameWithType> returns `1868-10-23` instead. <xref:System.Globalization.JapaneseCalendar> now rejects dates between `1868-09-08` and `1868-10-23` as invalid.

## Type of breaking change

This change is a [behavioral change](../../categories.md#behavioral-change).

## Reason for change

The change was made to reflect the latest Unicode CLDR data ([CLDR-11375](https://unicode-org.atlassian.net/browse/CLDR-11375)) and improved historical accuracy regarding the start of the Meiji era in Japan.

## Recommended action

Update any code that depends on the old value of <xref:System.Globalization.JapaneseCalendar.MinSupportedDateTime?displayProperty=nameWithType>. Avoid using Gregorian dates before `1868-10-23` with the <xref:System.Globalization.JapaneseCalendar>.

> [!NOTE]
> Japan did not adopt the Gregorian calendar until January 1, 1873 (Meiji 6). Prior to that date, the traditional lunisolar Tenpō calendar (with leap months) was used, so <xref:System.Globalization.JapaneseCalendar> should not be used for dates in 1872 (Meiji 5) or earlier. If your application doesn't need to handle historical dates from early Meiji years, consider rejecting them (for example, by throwing an <xref:System.ArgumentOutOfRangeException>) before passing them to <xref:System.Globalization.JapaneseCalendar>.

## Affected APIs

- <xref:System.Globalization.JapaneseCalendar?displayProperty=fullName>
- <xref:System.Globalization.JapaneseCalendar.MinSupportedDateTime?displayProperty=fullName>
