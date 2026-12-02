classDiagram
class Admin {
    +uid: string
    +name: string
    +email: string
    +role: "admin"
    +createdAt: Timestamp
}
<<Interface>> Admin
class Employee {
    +uid: string
    +name: string
    +email: string
    +empId: string
    +designation?: string | undefined
    +monthlySalary: number
    +cnic?: string | undefined
    +address?: string | undefined
    +createdBy: string
    +createdAt: Timestamp
    +isActive?: boolean | undefined
}
<<Interface>> Employee
class AttendanceRecord {
    +employeeUid: string
    +date: string
    +status: AttendanceStatus
    +inTime?: Timestamp | undefined
    +outTime?: Timestamp | undefined
    +leaveReason?: string | undefined
    +markedBy: string
    +lateMinutes?: number | undefined
    +earlyLeaveHours?: number | undefined
    +overtimeHours?: number | undefined
    +overtimeStatus?: "approved" | "rejected" | undefined
    +overtimeReason?: string | null | undefined
    +imageUrl?: string | undefined
    +createdAt: Timestamp
    +updatedAt?: Timestamp | undefined
}
<<Interface>> AttendanceRecord
class Holiday {
    +date: string
    +reason?: string | undefined
    +createdAt: Timestamp
}
<<Interface>> Holiday
class SalaryReport {
    +employeeUid: string
    +employeeName: string
    +empId: string
    +monthlySalary: number
    +presentDays: number
    +leaveDays: number
    +offDays: number
    +unmarkedDays: number
    +holidayDays: number
    +lateCount: number
    +halfDayCount: number
    +earlyLeaveHours: number
    +offDeduction: number
    +lateDeduction: number
    +halfDayDeduction: number
    +earlyLeaveDeduction: number
    +totalDeductions: number
    +netSalary: number
}
<<Interface>> SalaryReport
class AttendanceStats {
    +presentDays: number
    +leaveDays: number
    +offDays: number
    +lateDays: number
    +halfDayDays: number
    +earlyLeaveHours: number
    +estimatedNetSalary: number
}
<<Interface>> AttendanceStats
class PortalSettings {
    +currency?: string | undefined
    +logoUrl?: string | undefined
    +darkLogoUrl?: string | undefined
    +lightLogoUrl?: string | undefined
    +portalLightLogoUrl?: string | undefined
    +portalDarkLogoUrl?: string | undefined
    +loginLightLogoUrl?: string | undefined
    +loginDarkLogoUrl?: string | undefined
    +salaryStartDay?: number | undefined
    +officeStartTime?: string | undefined
    +officeEndTime?: string | undefined
    +lateMarkAfterMinutes?: number | undefined
    +enableCameraCapture?: boolean | undefined
    +updatedAt?: Timestamp | undefined
}
<<Interface>> PortalSettings
class SalaryPayment {
    +id?: string | undefined
    +employeeUid: string
    +salaryMonthKey: string
    +amount: number
    +paidAt: Timestamp
    +paidBy: string
    +notes?: string | undefined
}
<<Interface>> SalaryPayment
class DeductionCalculation {
    +offDeduction: number
    +lateDeduction: number
    +halfDayDeduction: number
    +earlyLeaveDeduction: number
    +totalDeductions: number
}
<<Interface>> DeductionCalculation
class AuthContextType {
    +user: User | null
    +role: UserRole
    +profile: Admin | Employee | null
    +loading: boolean
    +signIn: () => Promise<void>
    +signOut: () => Promise<void>
}
<<Interface>> AuthContextType
+cn(inputs: ClassValue[]): string
class RequireAuthProps {
    +children: React.ReactNode
    +role: UserRole
}
<<Interface>> RequireAuthProps
class ThemeContextType {
    +theme: Theme
    +toggleTheme: () => void
    +setTheme: (theme: Theme) => void
}
<<Interface>> ThemeContextType
class SettingsContextType {
    +settings: PortalSettings | null
    +loading: boolean
    +refreshSettings: () => Promise<void>
    +currencySymbol: string
    +salaryStartDay: number
    +officeStartTime: string
    +officeEndTime: string
    +lateMarkAfterMinutes: number
    +enableCameraCapture: boolean
    +lightLogoUrl?: string | undefined
    +darkLogoUrl?: string | undefined
    +portalLightLogoUrl?: string | undefined
    +portalDarkLogoUrl?: string | undefined
    +loginLightLogoUrl?: string | undefined
    +loginDarkLogoUrl?: string | undefined
}
<<Interface>> SettingsContextType
React.ButtonHTMLAttributes <|.. ButtonProps
class ButtonProps {
    +variant?: "default" | "destructive" | "outline" | "secondary" | "ghost" | "link" | undefined
    +size?: "default" | "sm" | "lg" | "icon" | undefined
}
<<Interface>> ButtonProps
React.TextareaHTMLAttributes <|.. TextareaProps
class TextareaProps
<<Interface>> TextareaProps
React.HTMLAttributes <|.. BadgeProps
class BadgeProps {
    +variant?: "default" | "destructive" | "outline" | "secondary" | "success" | "warning" | undefined
}
<<Interface>> BadgeProps
+Badge(__0: BadgeProps): JSX.Element
class DialogProps {
    +open?: boolean | undefined
    +onOpenChange?: ((open: boolean) => void) | undefined
    +children: React.ReactNode
}
<<Interface>> DialogProps
class ActivityItem {
    +uid: string
    +name: string
    +empId: string
    +time?: string | undefined
    +reason?: string | undefined
    +status: string
}
<<Interface>> ActivityItem
React.InputHTMLAttributes <|.. InputProps
class InputProps
<<Interface>> InputProps
class AddEmployeeDialogProps {
    +open: boolean
    +onClose: () => void
    +onSuccess: () => void
}
<<Interface>> AddEmployeeDialogProps
class EditEmployeeDialogProps {
    +employee: Employee
    +open: boolean
    +onClose: () => void
    +onSuccess: () => void
}
<<Interface>> EditEmployeeDialogProps
AttendanceRecord <|.. OvertimeRecord
class OvertimeRecord {
    +id: string
    +employeeName: string
    +empId: string
    +dateStr: string
}
<<Interface>> OvertimeRecord
+App(): JSX.Element
AuthContextType ..> "1" Admin
AuthContextType ..> "1" Employee
SettingsContextType ..> "1" PortalSettings
EditEmployeeDialogProps ..> "1" Employee