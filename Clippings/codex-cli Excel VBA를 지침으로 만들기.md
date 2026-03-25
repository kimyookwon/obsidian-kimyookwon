---
title: "[codex-cli] Excel VBA를 지침으로 만들기"
source: https://vintageappmaker.tistory.com/572
author:
  - "[[VintageappMaker]]"
published: 2025-10-11
created: 2026-01-06
description: codex-cli 업무 자동화codex는 개발자를 위한 AI 자동화 솔루션이다. gemini-cli도 같은 목적이긴 하지만 codex는 대화형이라기 보다는 agent형으로 "코딩을 위임"하는 성격이 강하다.1. 목적excel vba를 이용해 다수의 액셀파일에서 원하는 키워드의 위치를 찾는다.아래는 목적을 정리한 지침.png이다. gemini나 chatgpt 모두 멀티모달(음성, 동영상, 이미지)를 지원하기 때문에 가독성만 지켜준다면 이미지로 도식화한 프롬프트(지침)도 매우 쓸만하다.2. codex 실행codex의 특성 상 실행을 하기 전 확인하는 작업이 많다. 그러나 이러한 인터럭션(확인, 답변)이 개발에는 치명적인 단점이 된다. 그래서 보안에 문제가 없는 폴더로 이동하여 다음과 같은 명령어로 codex..
tags:
  - 엑셀vba
---
[본문 바로가기](https://vintageappmaker.tistory.com/#dkBody)

---

**관리 메뉴**
- [글쓰기](https://vintageappmaker.tistory.com/manage/entry/post "글쓰기")
- [방명록](https://vintageappmaker.tistory.com/guestbook "방명록")
- [관리](https://vintageappmaker.tistory.com/manage "관리")

## Vintage appMaker의 Tech Blog

## \[codex-cli\] Excel VBA를 지침으로 만들기 본문

### \[codex-cli\] Excel VBA를 지침으로 만들기

VintageappMaker 2025. 10. 11. 13:33

## codex-cli 업무 자동화

> codex는 개발자를 위한AI 자동화 솔루션이다. gemini-cli도 같은 목적이긴 하지만 codex는 대화형이라기 보다는 agent형으로 "코딩을 위임"하는 성격이 강하다.

## 1\. 목적

excel vba를 이용해 다수의 액셀파일에서 원하는 키워드의 위치를 찾는다.

아래는 목적을 정리한 지침.png이다. gemini나 chatgpt 모두 멀티모달(음성, 동영상, 이미지)를 지원하기 때문에 가독성만 지켜준다면 이미지로 도식화한 프롬프트(지침)도 매우 쓸만하다.

![](https://img1.daumcdn.net/thumb/R1280x0/?scode=mtistory2&fname=https%3A%2F%2Fblog.kakaocdn.net%2Fdna%2FK1T2I%2FbtsQ7LXuWoZ%2FAAAAAAAAAAAAAAAAAAAAAKU7OD_VGKGsE4zzfwc1G9jQMNFLkkvq3azNCUeGYiaW%2Fimg.png%3Fcredential%3DyqXZFxpELC7KVnFOS48ylbz2pIh7yKj8%26expires%3D1769871599%26allow_ip%3D%26allow_referer%3D%26signature%3DxJjzXV3OpLypkSmna9YlcQF7GKw%253D)

  
  

## 2\. codex 실행

codex의 특성 상 실행을 하기 전 확인하는 작업이 많다. 그러나 이러한 인터럭션(확인, 답변)이 개발에는 치명적인 단점이 된다. 그래서 보안에 문제가 없는 폴더로 이동하여 다음과 같은 명령어로 codex를 실행하는 것이 좋다.

```applescript
codex -a on-failure --sandbox workspace-write
```

![](https://img1.daumcdn.net/thumb/R1280x0/?scode=mtistory2&fname=https%3A%2F%2Fblog.kakaocdn.net%2Fdna%2Fzrcod%2FbtsQ6bwcMg3%2FAAAAAAAAAAAAAAAAAAAAAM5M-787gff2ehXsS4Emf9tw63s0sFP-5sCovrnuvWV7%2Fimg.jpg%3Fcredential%3DyqXZFxpELC7KVnFOS48ylbz2pIh7yKj8%26expires%3D1769871599%26allow_ip%3D%26allow_referer%3D%26signature%3DnfkE9zqZB94jpK9D4gqtFPNawsM%253D)

## 3\. 지침 전달

프롬프트를 직접 AI에 전달하는 방법은업무 자동화에서는 추천하지 않는다. 매우 구체적인 명령들이 실행되어야 하므로소스코드처럼 문서화되어 있어야 정확도가 높아진다. 그러므로 이미 만들었던 지침.png를 @키워드를 통해 지정하고 그 다음에 간략하게 목적을 제시하는 것이 좋다.

```applescript
@지침.png를 읽고 지침대로 액셀파일을 만든다.
```

![](https://img1.daumcdn.net/thumb/R1280x0/?scode=mtistory2&fname=https%3A%2F%2Fblog.kakaocdn.net%2Fdna%2FtCUUW%2FbtsQ5S4l1yG%2FAAAAAAAAAAAAAAAAAAAAAMyWtJjZ8-mL9o_29gX54qax_izdaN2P4e3NvSXwpIgb%2Fimg.jpg%3Fcredential%3DyqXZFxpELC7KVnFOS48ylbz2pIh7yKj8%26expires%3D1769871599%26allow_ip%3D%26allow_referer%3D%26signature%3DimmQg%252FDpT9%252FsbwFHkWbiAkRAXao%253D)

![](https://img1.daumcdn.net/thumb/R1280x0/?scode=mtistory2&fname=https%3A%2F%2Fblog.kakaocdn.net%2Fdna%2FMY7No%2FbtsQ571DMuo%2FAAAAAAAAAAAAAAAAAAAAAHJHELDFDVprhU7DQMSoiyHWy06fjtpE5Kc5r-IF6jsM%2Fimg.jpg%3Fcredential%3DyqXZFxpELC7KVnFOS48ylbz2pIh7yKj8%26expires%3D1769871599%26allow_ip%3D%26allow_referer%3D%26signature%3DyNYl0ZGFsOTQHURzwlPU5JNM5tk%253D)

## 4\. 코딩수행

윈도우즈의 codex에서는 파일 에디팅을 파이썬이나 powershell을 주로 사용한다. 수행 후, 삭제하는 경우가 종종 있지만 가끔은 삭제하지 않고 남겨둘 때도 있다. 이는 생성 AI가 랜덤 AI이기 때문이다. 코딩작업은 4분 7초가 걸렸다.생성된 결과물은 다음과 같다.

![](https://img1.daumcdn.net/thumb/R1280x0/?scode=mtistory2&fname=https%3A%2F%2Fblog.kakaocdn.net%2Fdna%2FdwPUmY%2FbtsQ4PmYTOY%2FAAAAAAAAAAAAAAAAAAAAAFcyGpAwIF77iprSl3DGyCNjy1_ZvJ-TjWOtn-blQa9A%2Fimg.jpg%3Fcredential%3DyqXZFxpELC7KVnFOS48ylbz2pIh7yKj8%26expires%3D1769871599%26allow_ip%3D%26allow_referer%3D%26signature%3D3aS1xUoYyW1Tg%252F4mJ2LkcvHU6HY%253D)

![](https://img1.daumcdn.net/thumb/R1280x0/?scode=mtistory2&fname=https%3A%2F%2Fblog.kakaocdn.net%2Fdna%2FcLmLD4%2FbtsQ7J6rAMC%2FAAAAAAAAAAAAAAAAAAAAALMCcoDSITJmWfVSD1Adc6r2s10GhJQOV_WOzKOYC6db%2Fimg.jpg%3Fcredential%3DyqXZFxpELC7KVnFOS48ylbz2pIh7yKj8%26expires%3D1769871599%26allow_ip%3D%26allow_referer%3D%26signature%3DnYDHTcp3H2lwJPYkIp3rcOwkVKw%253D)

- 생성된 create\_excel.ps1
```shell
$ErrorActionPreference = "Stop"

$excel = $null
$workbook = $null
$sheet = $null

try {
    $excel = New-Object -ComObject Excel.Application
    $excel.Visible = $false
    $excel.DisplayAlerts = $false

    $workbook = $excel.Workbooks.Add()
    $sheet = $workbook.Worksheets.Item(1)
    $sheet.Name = "Search"

    # Layout setup
    $sheet.Cells.Item(2, 2).Value2 = "키워드"
    $sheet.Range("C2:D2").Merge()
    $sheet.Range("C2:D2").HorizontalAlignment = -4108  # xlCenter
    $sheet.Range("C2:D2").VerticalAlignment = -4108    # xlCenter

    $sheet.Cells.Item(2, 5).Value2 = "경로명"
    $sheet.Range("F2:H2").Merge()
    $sheet.Range("F2:H2").HorizontalAlignment = -4131  # xlLeft

    $sheet.Rows.Item(2).RowHeight = 28

    $sheet.Columns.Item("B").ColumnWidth = 12
    $sheet.Columns.Item("C:D").ColumnWidth = 18
    $sheet.Columns.Item("E").ColumnWidth = 12
    $sheet.Columns.Item("F:H").ColumnWidth = 28
    $sheet.Columns.Item("I").ColumnWidth = 10

    $sheet.Range("B2:I4").Borders.LineStyle = 1 # xlContinuous
    $sheet.Range("B2:I4").Borders.Weight = 2    # xlMedium
    $sheet.Range("B4:I4").Borders.Item(9).Weight = 4  # xlEdgeBottom -> xlThick

    $sheet.Range("B5").Value2 = "파일 경로"
    $sheet.Range("C5").Value2 = "시트"
    $sheet.Range("D5").Value2 = "주소"
    $sheet.Range("E5").Value2 = "값"
    $sheet.Range("B5:E5").Font.Bold = $true
    $sheet.Range("B5:E5").Interior.Color = 14277081  # light fill

    # Search button
    $button = $sheet.Buttons().Add($sheet.Range("I2").Left + 2, $sheet.Range("I2").Top + 2, 60, 22)
    $button.Characters().Text = "검색"
    $button.OnAction = "SearchKeyword"

    # Helper text lines
    $sheet.Range("B3:I3").Merge()
    $sheet.Range("B3").Value2 = ""
    $sheet.Range("B4:I4").Merge()

    # Freeze panes for usability
    $sheet.Range("B6").Select() | Out-Null
    $sheet.Application.ActiveWindow.FreezePanes = $true

    # Add VBA module
    $module = $workbook.VBProject.VBComponents.Add(1) # vbext_ct_StdModule
    $module.Name = "SearchModule"
    $module.CodeModule.AddFromString(@'
Option Explicit

Private Const FIRST_RESULT_ROW As Long = 6

Sub SearchKeyword()
    On Error GoTo ErrHandler

    Dim ws As Worksheet
    Set ws = ThisWorkbook.Worksheets("Search")

    Dim keyword As String
    keyword = Trim$(CStr(ws.Range("C2").Value))

    Dim rootPath As String
    rootPath = Trim$(CStr(ws.Range("F2").Value))

    ws.Range("B" & FIRST_RESULT_ROW & ":E" & ws.Rows.Count).ClearContents
    If ws.Hyperlinks.Count > 0 Then ws.Hyperlinks.Delete

    If Len(keyword) = 0 Then
        MsgBox "키워드를 입력하세요.", vbExclamation
        Exit Sub
    End If

    If Len(rootPath) = 0 Then
        MsgBox "경로명을 입력하세요.", vbExclamation
        Exit Sub
    End If

    Dim fso As Object
    Set fso = CreateObject("Scripting.FileSystemObject")

    If Not fso.FolderExists(rootPath) Then
        MsgBox "유효한 경로가 아닙니다.", vbCritical
        Exit Sub
    End If

    Application.ScreenUpdating = False
    Application.EnableEvents = False
    Application.Calculation = xlCalculationManual

    Dim files As Collection
    Set files = CollectExcelFiles(rootPath)

    Dim outputRow As Long
    outputRow = FIRST_RESULT_ROW

    Dim fileItem As Variant
    For Each fileItem In files
        SearchWorkbook CStr(fileItem), keyword, ws, outputRow
    Next fileItem

    If outputRow = FIRST_RESULT_ROW Then
        ws.Cells(outputRow, "B").Value = "검색 결과가 없습니다."
    Else
        ws.Columns("B:E").AutoFit
    End If

Cleanup:
    Application.ScreenUpdating = True
    Application.EnableEvents = True
    Application.Calculation = xlCalculationAutomatic
    Application.StatusBar = False
    Exit Sub

ErrHandler:
    MsgBox "오류가 발생했습니다: " & Err.Description, vbCritical
    Resume Cleanup
End Sub

Private Sub SearchWorkbook(ByVal filePath As String, ByVal keyword As String, ByVal resultSheet As Worksheet, ByRef outputRow As Long)
    If StrComp(filePath, ThisWorkbook.FullName, vbTextCompare) = 0 Then Exit Sub

    Dim wb As Workbook
    On Error GoTo OpenFailed
    Set wb = Application.Workbooks.Open(Filename:=filePath, UpdateLinks:=False, ReadOnly:=True, AddToMru:=False)
    On Error GoTo 0

    Dim ws As Worksheet
    For Each ws In wb.Worksheets
        Dim firstAddress As String
        Dim resultCell As Range
        Set resultCell = ws.Cells.Find(What:=keyword, LookIn:=xlValues, LookAt:=xlPart, _
                                       SearchOrder:=xlByRows, SearchDirection:=xlNext, MatchCase:=False)
        If Not resultCell Is Nothing Then
            firstAddress = resultCell.Address
            Do
                WriteResult resultSheet, outputRow, filePath, ws.Name, resultCell.Address(False, False), CStr(resultCell.Value)
                Set resultCell = ws.Cells.FindNext(resultCell)
            Loop While Not resultCell Is Nothing And resultCell.Address <> firstAddress
        End If
    Next ws

Cleanup:
    If Not wb Is Nothing Then wb.Close SaveChanges:=False
    Exit Sub

OpenFailed:
    WriteResult resultSheet, outputRow, filePath, "열기 실패", "", "파일을 열 수 없습니다."
    Resume Cleanup
End Sub

Private Sub WriteResult(ByVal resultSheet As Worksheet, ByRef rowIndex As Long, ByVal filePath As String, _
                        ByVal sheetName As String, ByVal cellAddress As String, ByVal cellValue As String)
    resultSheet.Cells(rowIndex, "B").Value = filePath
    resultSheet.Cells(rowIndex, "C").Value = sheetName
    resultSheet.Cells(rowIndex, "D").Value = cellAddress
    resultSheet.Cells(rowIndex, "E").Value = cellValue

    Dim subAddress As String
    If Len(sheetName) > 0 And Len(cellAddress) > 0 Then
        subAddress = "'" & sheetName & "'!" & cellAddress
    Else
        subAddress = vbNullString
    End If

    On Error Resume Next
    If Len(subAddress) > 0 Then
        resultSheet.Hyperlinks.Add Anchor:=resultSheet.Cells(rowIndex, "B"), Address:=filePath, SubAddress:=subAddress, TextToDisplay:=filePath
        resultSheet.Hyperlinks.Add Anchor:=resultSheet.Cells(rowIndex, "D"), Address:=filePath, SubAddress:=subAddress, TextToDisplay:=cellAddress
    Else
        resultSheet.Hyperlinks.Add Anchor:=resultSheet.Cells(rowIndex, "B"), Address:=filePath, TextToDisplay:=filePath
    End If
    On Error GoTo 0

    rowIndex = rowIndex + 1
End Sub

Private Function CollectExcelFiles(ByVal rootPath As String) As Collection
    Dim results As New Collection
    Dim fso As Object
    Set fso = CreateObject("Scripting.FileSystemObject")
    If fso.FolderExists(rootPath) Then
        AddFolderFiles fso.GetFolder(rootPath), results
    End If
    Set CollectExcelFiles = results
End Function

Private Sub AddFolderFiles(ByVal folder As Object, ByRef results As Collection)
    Dim fileItem As Object
    For Each fileItem In folder.Files
        If IsExcelFile(fileItem.Name) Then
            results.Add fileItem.Path
        End If
    Next fileItem

    Dim subFolder As Object
    For Each subFolder In folder.SubFolders
        AddFolderFiles subFolder, results
    Next subFolder
End Sub

Private Function IsExcelFile(ByVal fileName As String) As Boolean
    Dim extPosition As Long
    extPosition = InStrRev(fileName, ".")
    If extPosition = 0 Then Exit Function

    Dim ext As String
    ext = LCase$(Mid$(fileName, extPosition + 1))

    Select Case ext
        Case "xlsx", "xlsm", "xlsb", "xls"
            If Left$(fileName, 2) <> "~$" Then
                IsExcelFile = True
            End If
    End Select
End Function
'@)

    $outputPath = Join-Path (Get-Location) "KeywordSearch.xlsm"
    $workbook.SaveAs($outputPath, 52) # 52 = xlOpenXMLWorkbookMacroEnabled
    $workbook.Close($true)
}
catch {
    Write-Error $_
}
finally {
    if ($sheet -ne $null) { [System.Runtime.InteropServices.Marshal]::ReleaseComObject($sheet) | Out-Null }
    if ($workbook -ne $null) { [System.Runtime.InteropServices.Marshal]::ReleaseComObject($workbook) | Out-Null }
    if ($excel -ne $null) {
        $excel.Quit()
        [System.Runtime.InteropServices.Marshal]::ReleaseComObject($excel) | Out-Null
    }
    [System.GC]::Collect()
    [System.GC]::WaitForPendingFinalizers()
}
```
[

KeywordSearch.xlsm

0.02MB

](https://blog.kakaocdn.net/dna/pOw2D/dJMcaajvJen/AAAAAAAAAAAAAAAAAAAAAMsPzhTsb7X_b7tSadFELUeubYNt0R6TdRQV2T6zohZg/KeywordSearch.xlsm?credential=yqXZFxpELC7KVnFOS48ylbz2pIh7yKj8&expires=1769871599&allow_ip=&allow_referer=&signature=KYlly4bOn4OpL7JzJSgfSpycAMY%3D&attach=1&knm=tfile.xlsm)

## 5.

## 액셀(VBA 수행)

지침의 95% 가까운 결과물이 나왔다. 결과적으로 데스크탑에서 Excel이나 HTML 같은 실생활(?)에 필요한 깨작한 프로그램들은 Codex-cli가 매우 만족도 높은 결과를 보여주고 있다.

![](https://img1.daumcdn.net/thumb/R1280x0/?scode=mtistory2&fname=https%3A%2F%2Fblog.kakaocdn.net%2Fdna%2FbWGcXh%2FbtsQ6hJCWCJ%2FAAAAAAAAAAAAAAAAAAAAAA4UjL3Ij1B535_ceecKikpHvQyJOEo0JeaSrDU48CwX%2Fimg.jpg%3Fcredential%3DyqXZFxpELC7KVnFOS48ylbz2pIh7yKj8%26expires%3D1769871599%26allow_ip%3D%26allow_referer%3D%26signature%3D%252BaVLhC1jmZ9qUUHNSRY343brUJ4%253D)

[저작자표시 (새창열림)](https://creativecommons.org/licenses/by/4.0/deed.ko)

#### ' > ' 카테고리의 다른 글

| [\[gemini-cli\] 내 PC(데스크탑)에서 실행되는 서버이름과 포트 가져오기](https://vintageappmaker.tistory.com/574) (0) | 2025.10.23 |
| --- | --- |
| [\[codex-cli\] HTML 코드스니펫으로 소스 자동화](https://vintageappmaker.tistory.com/573) (0) | 2025.10.17 |
| [\[gemini-cli\] 프롬프트로 excel을 data로 지정하기](https://vintageappmaker.tistory.com/571) (0) | 2025.10.02 |
| [\[ChatGPT\] Connector로 간단히 Notion 연동](https://vintageappmaker.tistory.com/570) (0) | 2025.09.27 |
| [\[gemini-cli\] 주식분석 - node.js와 연동하여 웹스크래핑](https://vintageappmaker.tistory.com/569) (0) | 2025.09.18 |

---

Blog is powered by [kakao](http://www.kakaocorp.com/) / Designed by [Tistory](http://www.tistory.com/)